# Path.net Protected VPS: Is Filtering Included or a $3 Add-On, Why 3.5 vs 40 Tbps Doesn't Compare, and What a Cheap Slice Really Costs (Full Plan Table)

A Path.net-protected VPS costs anywhere from about **$3/month** for a 512 MB KVM slice to **$105/month** for a 7-core, 28 GB machine. At BuyVM (Frantech), the filtering itself is a separate **$3/month per protected IP**, not something folded into the plan price.

That "included or add-on" question is the first filter to apply to any sales page. "Path.net protected" can mean an always-on scrubbing route, a paid option you add in the cart, or a default rule set that only covers traffic arriving from outside the provider's home country. The three are priced very differently. Below is the full BuyVM plan table with the prices its plan page and order store currently print, what the $3 actually buys, why the Tbps figures floating around don't compare, and the checkout details that decide your real monthly cost.

> **Quick pick:** the 1 GB slice at **$5.00/month** in the order store plus the **$3/month** protected IP covers a small site, a game server or a bot for **$8/month** total. Running something tiny? The $3.00 512 MB slice plus protection is $6.
> 👉 [Check current BuyVM KVM prices and cart totals](https://my.frantech.ca/aff.php?aff=7343)

## BuyVM's current KVM plans and what each one costs

BuyVM's two price lists don't match, and that's the first thing to know before you budget. The public plan page and the ordering store quote different numbers for the same memory sizes, so the cart is the only figure that matters.

| Plan | What's documented | Price as listed | Billing | Order |
| --- | --- | --- | --- | --- |
| Ryzen KVM 512 MB | 1 vCPU, 512 MB RAM, 10 GB NVMe, unmetered 1 Gbps, 1 IPv4 + /48 IPv6 | **$3.00/mo** (store) | Monthly, prorated to the 1st | [ order the 512 MB slice](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 1024 (1 GB) | KVM slice, unmetered 1 Gbps, /48 IPv6 | $3.50/mo on the plan page, $5.00/mo in the store | Monthly | [ see the 1 GB price in the cart](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 2048 (2 GB) | KVM slice, unmetered 1 Gbps, /48 IPv6 | $7.00/mo on the plan page, $10.00/mo in the store | Monthly | [ see the 2 GB price in the cart](https://my.frantech.ca/aff.php?aff=7343) |
| SLICE 4096 (4 GB) | KVM slice, unmetered 1 Gbps, /48 IPv6 | $15.00/mo (plan page) | Monthly | [ view the 4 GB slice](https://my.frantech.ca/aff.php?aff=7343) |
| Largest listed slice | 7 vCPU, 28 GB RAM, 560 GB storage | $105/mo | Monthly | [ view current flagship pricing](https://my.frantech.ca/aff.php?aff=7343) |

Two footnotes the table can't hold. The legacy Intel Slice 512 is advertised at **$24.00/year** but shows out of stock, which is where the "$2/month" figure in older comparisons comes from; the current Ryzen 512 MB is the $3.00 monthly listing. And BuyVM's lineup runs to seven KVM plans in total, with stock moving between locations week to week. Sizes between 4 GB and the 28 GB machine exist but weren't printed on the pages I checked, so I'd rather send you to the cart than guess at a number.

Storage VPS is a separate line starting at 250 GB for $7.00/month, and Block Storage Slabs add HDD space in 256 GB steps at $1.25/month, up to 10 TB per slab and eight slabs per server. Payment runs through card, PayPal, crypto and Alipay. Locations named on the site are Las Vegas, New York and Luxembourg (Roost).

## What the $3/month Path.net IP actually gives you

You get a second IP on a Path.net scrubbing route, and you have to switch to it yourself. BuyVM's wiki is unusually explicit here: in the Stallion panel, open the server, go to Networking, activate the DDoS-protected IP, turn the unprotected one off if you want, set the protected address as the Main IP, save, then reboot or restart networking. If `curl ipinfo.io` doesn't return the protected address afterwards, the switch didn't take.

The firewall lives in the same place, and this is the part people miss. Rules are configured **per protected IP** in BuyVM's own panel, not in a Path.net dashboard. More specific rules take precedence over broader ones, and the wiki's recommended starting point is to deny everything and then allow only the ports and protocols you actually serve. The DDoS firewall does nothing on an IP that isn't on the protected route.

The advertised capacity is **3.5+ Tbps and 700+ million packets per second, pooled per location** across protected customers, delivered through Path.net. Pooled per location is a more useful unit than the global network totals other hosts quote, because it tells you what's available where your server sits.

Three limits worth knowing before you pay:

- **Layer 7 isn't fully self-service.** BuyVM's wiki says some protection "may require a ticket to be enabled, namely some of the HTTP layer 7 protection." Budget a support round trip if you're defending a web app rather than a game server.
- **The SLA excludes application-layer floods.** 99.9% uptime, explicitly not counting downtime caused by L7 floods. That's an honest exclusion, and it tells you the volumetric guarantee is the real product.
- **Blocks are protectable.** You can put your own /24 or larger on the protected route, which matters if you're bringing address space with you.

## L3/L4 volumetric filtering vs L7, and why the difference changes your bill

The wiki lists what the filters catch: SYN, ACK, FIN, RST and fragmented TCP floods, UDP and ICMP floods, ping of death, smurf, reflected ICMP and UDP, teardrop, DNS request floods and cache poisoning, SIP request floods, SSL renegotiation and exhaustion attacks, malformed HTTP headers, slow HTTP requests, Slowloris and Pyloris, HOIC and LOIC, plus mixed SYN+UDP and ICMP+UDP floods. Volumetric and protocol-level attacks are handled by the scrubbing route.

Application-layer attacks are the awkward half. HTTP GET/POST floods and malformed-header attacks need the L7 filters, and at BuyVM part of that set is ticket-gated. Providers differ on this too: Nasulex exposes Path.net firewall rules as self-service inside its billing portal and advertises L7 filters for several service types, while REXE states plainly that customers manage rules in REXE's own panel and never touch Path.net's interface directly.

Ask one question that separates the offers: **does the default protection cover all inbound traffic, or only traffic arriving from abroad?** REXE documents that without its optional protection, its default L3/L4 rules only cover traffic from outside Turkey, and the paid add-on extends coverage to domestic and international traffic. If a host can't answer that, the "protected" label is doing marketing work rather than describing a route.

## Don't let the Tbps number carry you away

REXE publishes the clearest explanation of this on any host page I read: its **200 Gbps** figure is the local appliance capacity in Turkey, while **12 Tbps** is Path.net's total global network capacity, "not capacity dedicated to a single server." The same page notes that Gbps and Mpps are different measures, and a flood that's small in bandwidth can still be enormous in packets per second.

Now line up the numbers from current sales pages: BuyVM quotes 3.5+ Tbps pooled per location; NEXUS Hosting quotes **15 Tbps** anycast capacity in its technical specs and **40 Tbps** in a DDoS Shield panel further down the same page; GoodLeaf advertises 17 Tbps of Path.net mitigation across its range, budget plans included. Those figures describe global or fleet-wide capacity, so they can't be compared with each other and say nothing about the ceiling on your single IP.

What to ask instead: how much capacity is pooled at my location, what packet rate is handled, and what happens during a flood that exceeds it. BuyVM's published mitigation example, a 200 Gbit / 57.6 Mpps attack against a Minecraft community that stayed online without nullrouting, is more informative than any headline terabit number.

## The real monthly cost, beyond the sticker

**Protection can double a small plan.** A $3.00 slice plus a $3.00 protected IP is $6.00. On a $105 flagship the same $3 is noise. If your budget is tight and your workload isn't attack-prone, price the protection separately before deciding it's mandatory.

**Proration isn't a discount.** Services are prorated to the first of the month. Order on the 25th and you'll pay a partial amount now and a full month on the 1st, so don't read the first invoice as your ongoing rate.

**Check the amount charged, not the monthly equivalent.** Virtualized lists its Starter plan at "$12.49/mo" with a footnote that **$37.49 is charged quarterly**. That's $12.49 per month, but it's $37.49 leaving your account in one go. Whatever host you pick, compare the single charge, not the divided number.

**The refund window is 3 days.** That's short, and it's the main reason to test the protected IP switch, the firewall rules and your application inside the first 72 hours rather than the first month. NEXUS offers 30 days by comparison. Nightly backups cost 10% of the plan price on top; snapshots are free, five per location.

**Stock is the wildcard.** Small slices sell out routinely, and the store is the only place showing what's available right now. Third-party ratings reflect the same friction: Trustpilot sat at 3.8 from 948 reviews in late October 2026, with support hours described inconsistently across BuyVM's own pages (the terms say 24 hours on weekdays, the FAQ lists 0700–1900 PST). Support is ticket-only and the service is unmanaged.

## Who shouldn't buy this

If you want managed support, this isn't it. Tickets run through the billing portal, the service is explicitly unmanaged, and the pages disagree about staffing hours.

If you need Windows, note that sysprepped Windows Server templates come at no licence charge only on KVM slices of **1 GB RAM or more**, so the $3.00 tier is out.

If your threat model is application-layer, a $3 Path.net IP won't fully cover you: L7 HTTP filters may need a ticket and the SLA excludes app-layer downtime.

If you need capacity today, stock shortages will decide for you. NEXUS bundles Path.net into every plan from $4.99/month with a 30-day money-back guarantee; Virtualized bundles it from $12.49/month billed quarterly; Nasulex bundles it from $8/month in Chicago. You pay more per gigabyte of RAM (BuyVM's median is around $5 per GB) for the cheaper entry point and the block storage.

## How to choose, and what to confirm before you pay

Match the plan to the job: a bot, a VPN endpoint or a small static site fits the **$3.00 512 MB** slice. A Minecraft server or a site with a real database wants **1 GB at $5.00** or **2 GB at $10.00**, and the protected IP on top. Anything CPU-heavy should skip to the 4 GB tier or above, because the small slices are shared and the flagship is where the dedicated cores are.

Before you check out, confirm six things:

1. Is Path.net filtering included in the plan price, or a per-IP add-on?
2. Does the default rule set cover all inbound traffic or only foreign sources?
3. Where do you edit firewall rules, and which filters need a support ticket?
4. What exact amount is charged today, and on what cycle?
5. How long is the refund window, and does it cover add-ons?
6. Do backups or snapshots cost extra, and how much?

At BuyVM the answers are: add-on, per IP, edited in Stallion, some L7 by ticket, prorated to the 1st, three days. The protection is real and the price is low; the reason to buy is that $3 buys a scrubbing route you control, not a promise on a sales page.

👉 [Start with the 1 GB slice and add the protected IP](https://my.frantech.ca/aff.php?aff=7343)
