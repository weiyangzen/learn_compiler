# Research: sources/bpf-next/include/linux/atmdev.h

Source group: `group-003741-6abdc1c8b840`
Grouped report: `Docs/researches/groups/group-003741-6abdc1c8b840_research.md`

## `sources/bpf-next/include/linux/atmdev.h`
- Purpose: core in-kernel ATM device/VCC API, object layouts, driver ops, accounting helpers, registration, notifiers, and ioctl extension hooks.
- Important symbols: `struct atm_vcc`, `struct atm_dev`, `struct atmdev_ops`, `struct atmphy_ops`, `struct atm_skb_data`, status/flag enums, accounting helpers (`atm_account_tx`, `atm_return_tx`, `atm_charge`, `atm_alloc_charge`), device ref helpers, registration APIs, and notifier/ioctl registration.
- Dependencies/integration: central header for ATM stack, sockets, sk_buffs, procfs, compat, sysfs/class devices, and module ownership.
- Risks/study notes: reference/accounting rules are subtle. `struct sock` is the first member of `atm_vcc`, and skb control buffer overlay via `ATM_SKB()` is ABI-like internal coupling. Driver callbacks span open/send/QoS/PHY/proc/ioctl paths, so lifetime discipline is critical.
