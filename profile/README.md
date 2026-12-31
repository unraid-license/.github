Buying an Unraid license is simpler once you separate two things that often get mixed together: **you are buying the software permanently**, but Starter and Unleashed only include **one year of OS updates**. Keeping the version you already have does not require another payment. Receiving later OS updates does.

The current lineup is **Starter at $49, Unleashed at $109, and Lifetime at $249**, all one-time purchases priced per server. The right choice mostly depends on how many storage devices will be attached before array start and how much you care about future updates, not on features: all three licenses include the full Unraid experience.

<img width="3259" height="1716" alt="image" src="https://github.com/user-attachments/assets/bb1708f4-3ff2-41c1-8384-e1df467b6887" />

**Disclosure:** purchase links in this article are affiliate links. If you buy through one, I earn a commission at no extra cost to you. I have made the buying recommendations below on the basis of what you will actually use and pay over time, including the renewal costs that are easy to overlook.

**Prices and licensing terms below were checked against Unraid’s official pricing and licensing pages in December 2026.** Unraid says prices are subject to change, so treat the checkout and WebGUI upgrade screens as the final authority.

| License | Price and billing | Device limit and updates | Purchase |
| --- | --- | --- | --- |
| **Starter** | **$49 USD, one time**; perpetual license | Up to 6 attached storage devices; includes 1 year of updates, then an optional **$36/year** extension | [ Buy Starter on the official pricing page](https://unraid.net/pricing?via=a68991) |
| **Unleashed** | **$109 USD, one time**; perpetual license | Unlimited attached storage under Unraid’s license rules, subject to hardware and OS limits; includes 1 year of updates, then an optional **$36/year** extension | [ Buy Unleashed on the official pricing page](https://unraid.net/pricing?via=a68991) |
| **Lifetime** | **$249 USD, one time**; perpetual license | Same unlimited-storage allowance as Unleashed; includes updates for the life of the product and no annual extension fee | [ Buy Lifetime on the official pricing page](https://unraid.net/pricing?via=a68991) |

If you just want the shortest possible answer:

- Choose **Starter** for a small, stable build that will stay within six attached storage devices and where you are comfortable paying only for updates you want.
- Choose **Unleashed** if you need more than six devices or want room to grow, but do not expect to keep buying updates indefinitely.
- Choose **Lifetime** if you want unlimited device capacity and lifetime updates from the outset, especially if you would otherwise keep renewing Starter or Unleashed for many years.

You can also try the entire system before spending anything. Unraid’s trial is free, requires no credit card, and lasts 30 days.

## What every Unraid license includes

There is no “good NAS features versus premium NAS features” split here. Starter, Unleashed, and Lifetime all include:

- A parity-protected NAS array, plus storage pools supporting **ZFS, Btrfs, and XFS**
- **Docker containers**, with applications such as Plex, Jellyfin, Nextcloud, and Immich available through the wider Community Apps ecosystem
- Full **virtual machine** support for Windows, Linux, and other operating systems
- Community Apps, with **10,000+ apps and plugins**
- VPN and **Tailscale** support for encrypted remote access
- Access to Unraid’s community support channels

The practical differences are therefore device allowance and update eligibility. You do not have to buy a more expensive license to get Docker, VMs, ZFS, or the core storage features.

Each license is for **one server**. A second server needs its own license. Unraid also sells licenses through its WebGUI and through activation codes purchased on the website. Activation codes do not expire and can be redeemed later, which is useful if you are assembling a server before it is ready for deployment.

Unraid states that **all sales are final**, so use the trial rather than treating a purchase as reversible. If you are buying for customers as an OEM or reseller, checkout has an **OEM** option: enter your customer’s name and email address and the key will be issued in the customer’s name and sent to them. Unraid offers special pricing for bulk OEM or reseller orders of **10 or more licenses**; those require contacting Unraid directly.

## The device limit is six attached storage devices, not necessarily six hard drives

Starter’s advertised “6 devices” needs a careful reading. It is the limit on **total attached storage devices**, not six data disks in addition to everything else.

According to Unraid’s licensing FAQ, attached storage includes devices present before array start, with **one eMMC device and one USB device excluded**. That means a SATA or NVMe SSD used for a cache pool can count toward Starter’s limit. Your USB flash boot device is not what you should be counting when planning the six-device budget; the exclusions matter because they prevent people from assuming that any small boot or cache device is automatically free of license counting.

Here are the current limits for the three licenses:

| License | Parity-protected array | Named pools | Devices per pool | Total attached storage devices |
| --- | ---: | ---: | ---: | ---: |
| Starter | Up to 6, including parity | Up to 6 | Up to 6 | Up to 6 |
| Unleashed | Up to 30: 28 data + 2 parity | Up to 34 | Up to 200 | Unlimited under the license |
| Lifetime | Up to 30: 28 data + 2 parity | Up to 34 | Up to 200 | Unlimited under the license |

For Starter, a server with **five data drives, one parity drive, and no additional attached storage devices** uses all six. Adding a cache SSD makes seven and puts you beyond Starter’s limit. Likewise, six data drives plus parity is already seven drives for license purposes. That distinction alone can justify checking your parts list before choosing the $49 tier.

“Unlimited” on Unleashed and Lifetime also has a precise meaning. You are not restricted by the license’s total attached-device count, but you are still limited by your hardware and Unraid OS. The array and pool limits in the table above remain real limits; unlimited total attached storage does not turn the parity-protected array into a 200-drive array.

If you expect to move beyond six attached storage devices soon, buying Unleashed outright costs **$109**. Buying Starter and later upgrading to Unleashed costs **$49 + $69 = $118**, or $9 more for the ability to decide later. That is a small premium for flexibility, not a trap.

## What happens when the included year of updates ends

Starter and Unleashed remain yours permanently. The $36 annual extension is **optional**, and declining it does not switch Unraid into a subscription where access disappears when payment stops.

If you let the update period lapse, you:

- Keep your license and can continue running your current Unraid OS version indefinitely
- Do not receive new feature releases or upgrades to new major versions
- Remain able to install patch releases within the minor version available when eligibility ended, while that minor version is still supported
- Can extend later at the then-current extension price, rather than repurchasing the license

There is an important qualification to “keep your current version forever”: **keeping the software working is not the same as continuing to receive security and bug fixes.**

Unraid supports the **two most recent publicly released minor versions** at any given time. Public releases include Stable, Release Candidate, and Beta builds. When a newer minor or major version becomes public, including a public Beta or RC, the oldest supported minor version can reach end of life. Once your minor version is end-of-life, you can still run it, but it no longer receives security patches or bug fixes.

The support window is therefore version-based, not a promise of a fixed number of calendar months. If Unraid releases minor versions quickly, that window can move faster than someone expecting a year or more of security maintenance might assume.

A lapsed-license example from Unraid’s own FAQ makes the patch rule concrete: if your license lapsed at **7.1.0**, you can install **7.1.x** patch releases while the 7.1 minor series remains supported. That rule does not give you an ongoing right to 7.2, 7.3, or later minor versions.

For most home users, a sensible way to think about the extension fee is this:

- You do not owe $36 merely to keep using the server.
- You should budget for it if you want to stay on a supported release and continue receiving security fixes.
- It is worth paying particular attention to update eligibility if the server is exposed to the internet or handles valuable data.

Beta and RC testers have one extra rule to know. Your license must be eligible for OS updates on the stable release date to receive that stable version. If it expires before the stable release, you must extend the license to upgrade or roll back to a supported stable version. Unraid’s FAQ also says pre-releases are for testing, may contain bugs, and belong on non-production systems.

## What five and seven years actually cost

The upfront prices make Lifetime look expensive beside Starter. The comparison changes if you intend to keep receiving updates every year.

These totals assume the $36 extension price does not change and that you renew continuously. They are cumulative spending scenarios, not extra fees Unraid forces you to pay.

| Scenario | Starter with uninterrupted extensions | Unleashed with uninterrupted extensions | Lifetime |
| --- | ---: | ---: | ---: |
| Upfront purchase | $49 | $109 | $249 |
| After 3 years | $121: $49 + 2 × $36 | $181: $109 + 2 × $36 | $249 |
| After 5 years | $193: $49 + 4 × $36 | $253: $109 + 4 × $36 | $249 |
| After 7 years | $265: $49 + 6 × $36 | $325: $109 + 6 × $36 | $249 |

Two crossover points stand out:

- **Unleashed** passes Lifetime’s upfront price during year five under continuous extension spending.
- **Starter** remains cheaper through year six and passes Lifetime during year seven.

That makes Lifetime a particularly natural fit for someone who already knows they want long-term updates and is comparing against years of renewals. It is less compelling for a hobby server you may retire, replace with something else, or simply leave on a working version.

Starter’s flexibility is also reasonably priced. Moving later from Starter to Unleashed for $69 brings your total software and upgrade spend to **$118**, just $9 above buying Unleashed at the start. Moving from Starter to Lifetime for $209 brings your pre-renewal license spend to **$258**, compared with $249 if you had bought Lifetime initially. Unleashed to Lifetime has the same $9 decision-later premium: **$109 + $149 = $258**.

Prices can change, of course, and extension fees paid along the way are additional. Still, starting on a smaller license is not a punitive upgrade path at the current figures.

## Which license fits your server?

### Starter makes sense when six is genuinely your ceiling

Starter is a good fit for a compact NAS with, for example, two to five data drives, parity where desired, and no cache or other attached storage pushing the total over six. It also suits a server you intend to configure, make stable, and leave running without chasing every OS release.

It is less comfortable for a chassis you expect to fill gradually. Count parity and cache before you decide, not just the number of data disks in your original plan.

If you want the lowest upfront entry into Unraid, [👉 compare and buy Starter from the official license page](https://unraid.net/pricing?via=a68991).

### Unleashed is the straightforward growing-server choice

Unleashed removes the license’s total attached-device bottleneck and gives you the same array, pool, and per-pool limits as Lifetime. It costs $60 more than Starter upfront.

Its trade-off is update pricing, not features. If you expect to renew every year for at least five years, Lifetime deserves a serious look because Unleashed’s five-year cumulative cost reaches $253 at an unchanged $36 extension fee.

If your priority is building beyond six storage devices now and keeping your initial spending lower, [👉 buy Unleashed through the official pricing page](https://unraid.net/pricing?via=a68991).

### Lifetime is the clean answer for two specific combinations

Lifetime is the current tier that combines **lifetime updates** with **no total attached-storage cap**. Choose it when either of those matters enough that you do not want to manage the compromise later.

It makes strong financial sense for long-term, continuously updated systems. It can be harder to justify for a fixed two-drive backup box whose owner mainly wants security updates: you are also paying for unlimited storage capacity you may never use, and there is currently no official $49–$150 tier offering six devices with lifetime updates. In that situation, the honest choice is between Lifetime at $249 and Starter with paid updates when you want them, not pretending Unleashed solves a lifetime-update requirement.

For a long-lived main server where you want both capacity and updates settled permanently, [👉 buy Lifetime from the official pricing page](https://unraid.net/pricing?via=a68991).

## Current upgrade prices, including older Basic, Plus, and Pro keys

You can upgrade from the WebGUI under **Tools → Registration**, or through Unraid’s account portal by selecting your key and using the upgrade option. These are one-time upgrade fees; upgrading does not change the fact that Starter and Unleashed belong to the update-extension family while Lifetime includes lifetime updates.

| Upgrade path | One-time upgrade fee | New device limit |
| --- | ---: | --- |
| Starter → Unleashed | $69 USD | Unlimited under the license rules |
| Starter → Lifetime | $209 USD | Unlimited under the license rules |
| Unleashed → Lifetime | $149 USD | Unlimited under the license rules |
| Basic → Unleashed | $49 USD | Unlimited under the license rules |
| Plus → Unleashed | $19 USD | Unlimited under the license rules |
| Basic → Plus | $89 USD | Up to 12 attached devices |
| Basic → Pro | $139 USD | Unlimited under the license rules |
| Plus → Pro | $109 USD | Unlimited under the license rules |

If you already own a **Basic, Plus, or Pro key**, do not treat it as obsolete just because those tiers are no longer sold. They became legacy keys when Starter, Unleashed, and Lifetime replaced them for new purchases on **March 27, 2024**. Existing Basic, Plus, and Pro holders were grandfathered with lifetime updates, and they still have upgrade paths.

That grandfathered update benefit is exactly why legacy owners should pause before converting. Moving a Basic or Plus key into Unleashed gives you a different device allowance and upgrade cost, but Unleashed is a newer-family license with one year of updates included rather than lifetime updates. Confirm the current terms shown in your account before converting a legacy key you value primarily for its permanent update eligibility.

Some 2024 launch articles still quote lower legacy-upgrade figures. Those are historical launch figures, not the current amounts to budget from. Use the live WebGUI or account-portal quote when paying.

## How the free trial works

Unraid’s trial is unusually useful because it is not a reduced-feature demo:

- It lasts **30 days**
- It provides full Unraid functionality
- It has no attached-storage device limit
- It requires a quality USB flash drive and Unraid’s USB Flash Creator for a typical USB installation
- It requires an internet connection at boot for initial validation

When the trial expires, **the array stops**. You can then buy a license or request a trial extension. That behavior applies to the trial, not to a paid perpetual license after its update period lapses.

You can extend the trial **twice, by 15 days each time**, for up to **60 days total**. To request an extension, stop the array, go to **Tools → Registration**, and click **Request Extension**. After two extensions, Unraid does not grant further extensions. If you have extensions remaining and the option is missing or fails, contact Unraid support with the boot device’s GUID shown on the Registration page.

A trial key itself cannot be moved to a new boot device. If you want to change to better USB media before buying, Unraid’s guidance is to move your configuration to the new media and then purchase a registration key; the original trial cannot simply be continued on the new device.

The practical way to use the trial is to test the things that can go wrong before money is involved: your motherboard and storage controllers, HBA detection, network interfaces, cache SSDs, VMs, and the specific Docker containers you care about. Also confirm that your final storage layout fits Starter if that is the tier you intend to buy.

## Buying, installing, and replacing a boot drive without losing your license

After purchase, you can install the key without treating it like a physical piece of hardware tied to one USB stick forever.

### Install the key

From **account.unraid.net/keys** in your account, view the key’s options and copy its Key URL. In the server’s WebGUI, go to **Tools → Registration**, find **Install Key** near the bottom, paste the URL into **Key file URL**, and click **Install**.

You can also put the registration `.key` file into the `config` directory of the `flash` network share. Afterwards, stop and start the array in the WebGUI so the new key is applied.

For manual installation on USB media, back up the boot device first. Shut down the server, insert the USB drive into another computer, and copy the `.key` file into `/config`. Make sure it is the **only `.key` file** in that folder by removing others, then safely eject the drive, reinstall it, and reboot. These manual USB steps do not apply if you have configured internal boot.

You can check your current license type and registration details at any time under **Tools → Registration**.

### Transfer the license after a USB boot device fails

A failed USB drive does not mean buying Unraid again. The recovery process is:

1. Prepare new, good-quality boot media.
2. Install Unraid OS on it using USB Flash Creator or a supported manual method.
3. Boot the server from the new device.
4. Open **Tools → Registration** in the WebGUI.
5. Click **Replace Key** and follow the prompts.

The first transfer can be done at any time. Subsequent automated transfers are allowed once every **12 months**. If you need another transfer sooner, Unraid support can help manually with your old and new USB GUIDs.

Keep a boot-device backup as routine maintenance, not only after a failure. Unraid Connect is the recommended option; you can also use the local backup feature under **Main → Boot Device → Boot Device Backup** on current releases. Releases before 7.3.0 label the relevant area **Main → Flash device → FLASH BACKUP**.

If registration returns an error saying the GUID is already registered to another user, Unraid identifies the cause as a boot device without a unique hardware ID. Use a different quality USB flash drive rather than repeatedly attempting registration on the same media.

## The decision I would make with your parts list

Before opening checkout, write down four numbers and preferences:

1. **Total attached storage devices before array start**, including parity and any cache SSD that counts toward the limit
2. Whether that total is likely to exceed six during the life of the server
3. Whether you will pay to stay current or happily remain on a stable version for long periods
4. Whether you want lifetime updates even though you may never need unlimited storage

Then the choice usually resolves itself:

- Six devices or fewer, price-sensitive, flexible about updates: **Starter, $49**
- More than six devices or likely growth, lower upfront cost: **Unleashed, $109**
- Unlimited storage plus lifetime updates: **Lifetime, $249**

Still unsure about hardware compatibility or whether six devices will be enough? Run the full 30-day trial first. Once you have that answer and are ready to buy without risking a sale that cannot be refunded, [👉 open Unraid’s official pricing page to purchase the right license](https://unraid.net/pricing?via=a68991).
