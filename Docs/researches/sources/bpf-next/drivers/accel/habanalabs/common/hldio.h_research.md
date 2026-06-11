# Research: sources/bpf-next/drivers/accel/habanalabs/common/hldio.h

Source group: `group-000980-96df33fb4ebc`
Grouped report: `Docs/researches/groups/group-000980-96df33fb4ebc_research.md`

## `sources/bpf-next/drivers/accel/habanalabs/common/hldio.h`
- Purpose: public header for the optional HLDIO feature, including compile-time gating, exposed structs, lifecycle/ioctl hooks, and fallback stubs.
- Important symbols/config: `CONFIG_HL_HLDIO` controls whether real APIs or `-EOPNOTSUPP`/`-ENOTTY` stubs are emitted; key structs are `hl_p2p_region`, `hl_dio_stats`, `hl_dio`; `hl_poll_timeout_condition` is a local polling macro specialized for this feature.
- Dependencies: kernel FS/types headers, per-CPU counters, ktime/delay helpers, and forward declarations for `hl_device`/`hl_ctx`/`file`.
- Integration role: lets the rest of the driver compile against one interface regardless of feature enablement; debugfs hooks are separately gated by `CONFIG_DEBUG_FS`.
- Risks: the header advertises additional APIs (`hl_hldio_init`, `hl_hldio_ioctl`, debugfs hooks) whose implementations are not in this prompt, so consumers must treat this as only part of the subsystem contract; the custom polling macro intentionally omits simulator support.
- Study notes: useful as the subsystem boundary document. It shows which pieces are core (`hl_dio_start/stop`, P2P region management) versus optional control/debug integration.
