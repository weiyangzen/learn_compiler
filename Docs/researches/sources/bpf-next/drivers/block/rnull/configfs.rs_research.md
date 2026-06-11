# Research: sources/bpf-next/drivers/block/rnull/configfs.rs

Source group: `group-001068-3038a56cf114`
Grouped report: `Docs/researches/groups/group-001068-3038a56cf114_research.md`

## `sources/bpf-next/drivers/block/rnull/configfs.rs`
Purpose: configfs control plane for the Rust null block driver, roughly mirroring `null_blk`-style runtime configuration.

Important symbols/configuration:
- `subsystem()` creates configfs subsystem `rnull`.
- Top-level `features` attribute advertises configurable fields: `blocksize,size,rotational,irqmode`.
- `DeviceConfig` child groups expose attributes:
  - `power`
  - `blocksize`
  - `rotational`
  - `size`
  - `irqmode`
- `IRQMode` enum: `None` or `Soft`.
- `DeviceConfigInner` stores pending/live configuration and optional `GenDisk<NullBlkDevice>`.

Dependencies:
- Rust kernel configfs API/macros, `GenDiskBuilder`, mutexes, string parsing helpers.
- `NullBlkDevice::new()` from `rnull.rs`.

Integration role:
- Sole userspace-facing management API for the Rust driver.
- Powering on instantiates a `GenDisk`; powering off drops it.

Risks:
- Attribute stores reject mutation while powered (`EBUSY`), so device reconfiguration requires explicit power cycling.
- `capacity_mib` accepts any parsed `u64`; no explicit upper-bound validation is visible here.
- `IRQMode` currently only supports two numeric values exposed as `"0"`/`"1"`.

Study notes:
- The implementation keeps the mutex inside the pinned data because of a noted pin-init coercion limitation.
- `power` toggling is idempotent: repeated same-state writes do nothing.
- `blocksize` validation delegates to `GenDiskBuilder::validate_block_size()`.
