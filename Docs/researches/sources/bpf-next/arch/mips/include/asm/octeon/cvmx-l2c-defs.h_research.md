# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-l2c-defs.h

Source group: `group-000778-458c3acf7101`
Grouped report: `Docs/researches/groups/group-000778-458c3acf7101_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-l2c-defs.h`
- Purpose: register-address and bitfield definition header for the L2 cache controller CSR block.
- Important symbols: `CVMX_L2C_*` macros map fixed CSR addresses and indexed per-block/per-counter address formulas. Unions like `cvmx_l2c_cfg`, `cvmx_l2c_ctl`, `cvmx_l2c_dbg`, `cvmx_l2c_pfctl`, `cvmx_l2c_tadx_tag`, and ECC/error unions describe register layouts.
- Dependencies: includes `uapi/asm/bitfield.h` for `__BITFIELD_FIELD`; assumes `CVMX_ADD_IO_SEG` is available from surrounding OCTEON headers.
- Integration role: foundational ABI/header layer for any L2 control code. Higher-level code can compose typed CSR values instead of manual shifts and masks.
- Risks: raw addresses and field widths are hardware-ABI sensitive; misuse of block/count indices is only partly guarded by masking in macros; no endianness-specialized structs here, so correctness depends on the `__BITFIELD_FIELD` abstraction.
- Study notes: the file cleanly separates controller-global CSRs (`CFG`, `CTL`, `DBG`, `PFCTL`) from per-TAD/per-tag arrays, which hints at how later code should distinguish global cache policy from per-bank diagnostics.
