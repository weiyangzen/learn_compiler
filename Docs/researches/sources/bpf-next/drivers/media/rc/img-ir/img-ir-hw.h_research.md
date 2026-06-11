# Research: sources/bpf-next/drivers/media/rc/img-ir/img-ir-hw.h

Source group: `group-002230-019f5abb7b89`
Grouped report: `Docs/researches/groups/group-002230-019f5abb7b89_research.md`

## `sources/bpf-next/drivers/media/rc/img-ir/img-ir-hw.h`
- Public hardware-decoder interface/header for the ImgTec driver family: defines code types, timing/filter/control structs, decoder callback ABI, runtime hardware state, and `CONFIG_IR_IMG_HW` stubs.
- Important types are `struct img_ir_decoder`, `struct img_ir_control`, timing structs, `struct img_ir_filter`, `struct img_ir_reg_timings`, and `struct img_ir_priv_hw`; these form the contract used by per-protocol files and the main driver.
- Depends on `rc-core.h` for protocol/filter enums and exposes extern decoder instances (`img_ir_nec`, `img_ir_jvc`, etc.), so it is the central compile-time integration point for protocol modules.
- Study note: the decoder ABI is intentionally split between static protocol description (`timings`, `control`, `repeat`) and interrupt-safe translation callbacks (`scancode`, `filter`).
