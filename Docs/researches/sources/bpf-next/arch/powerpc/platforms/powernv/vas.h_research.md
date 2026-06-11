# Research: sources/bpf-next/arch/powerpc/platforms/powernv/vas.h

Source group: `group-000848-744185310d6d`
Grouped report: `Docs/researches/groups/group-000848-744185310d6d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/vas.h`
Purpose: internal VAS platform contract: register offsets/bitfields, core structs (`vas_instance`, `pnv_vas_window`, `vas_winctx`), helpers for MMIO access, and PSWID encode/decode rules. It is effectively the subsystem ABI between `vas.c`, `vas-window.c`, `vas-fault.c`, and debug code.

Dependencies/integration: includes generic `asm/vas.h` plus Linux locking/IDA/MMIO headers; macros like `VREG()` and `SET_FIELD` consumers in `vas-window.c` depend on these definitions being exact. Risks are bitfield fragility, very large per-instance `windows[VAS_WINDOWS_PER_CHIP]` storage, and the `encode_pswid()` layout being critical to fault handling.
