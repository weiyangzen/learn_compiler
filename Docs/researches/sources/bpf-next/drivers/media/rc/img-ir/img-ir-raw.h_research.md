# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-raw.h

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-raw.h`
- Header for ImgTec raw-mode support, defining `struct img_ir_priv_raw`, function prototypes, and `CONFIG_IR_IMG_RAW` no-op stubs.
- The runtime state is intentionally small: `rdev`, edge-echo `timer`, and `last_status`.
- Integration role is feature gating: callers can compile against one API regardless of whether raw mode is enabled in Kconfig.
- Study note: `img_ir_raw_enabled()` mirrors the hardware-side `img_ir_hw_enabled()` pattern from `img-ir-hw.h`.
