# Research: sources/bpf-next/drivers/net/fjes/fjes.h

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fjes/fjes.h`
- Purpose: Driver-wide public header for the FUJITSU Extended Socket netdevice layer.
- Important symbols/config: `struct fjes_adapter`, timing constants like `FJES_TX_RETRY_INTERVAL`, `FJES_IRQ_WATCH_DELAY`, debugfs stubs, and exported globals `fjes_driver_name`, `fjes_driver_version`, `fjes_support_mtu`.
- Dependencies: Includes ACPI and `fjes_hw.h`; `struct fjes_adapter` embeds NAPI, work items, workqueues, a `struct fjes_hw`, and optional debugfs dentries.
- Integration role: Shared state contract between `fjes_main.c`, `fjes_ethtool.c`, and `fjes_debugfs.c`.
- Risks: Many async paths share flags/bitmasks in `struct fjes_adapter`; correctness depends on workqueue/locking discipline implemented elsewhere.
- Study notes: Read this first for the driver’s software architecture: one adapter object owns all work items and the embedded hardware object.
