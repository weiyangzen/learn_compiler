# Research: sources/binutils-gdb/gdb/nat/aarch64-scalable-linux-ptrace.c

Source group: `group-000332-760403e3e742`
Grouped report: `Docs/researches/groups/group-000332-760403e3e742_research.md`

## `sources/binutils-gdb/gdb/nat/aarch64-scalable-linux-ptrace.c`
- Purpose: Linux ptrace support for AArch64 scalable state: SVE, streaming SVE, SME ZA, and SME2 ZT, including register-buffer marshaling and vector-length management.
- Important symbols/config: `aarch64_has_*_state`, `read_*_header`/`write_*_header`, `aarch64_sve_get_vq`/`set_vq`, `aarch64_za_get_svq`/`set_svq`, fetch/store helpers for SVE/ZA/ZT regsets, `aarch64_initialize_za_regset`, and the `*_regs_copy_*_reg_buf` adapters.
- Dependencies/integration: tightly coupled to Linux `NT_ARM_*` regsets, scalable-arch layout macros (`SVE_PT_*`, `ZA_PT_*`), `reg_buffer_common`, and runtime feature tests like `supports_zt_registers`.
- Risks/study notes: this file handles lazy kernel state initialization and multiple representations of SIMD/SVE state, so header-size and VL validation are critical. The big-endian helper `aarch64_maybe_swab128` appears visibly broken: it indexes `src[size - i]` and never writes the last byte, implying an off-by-one byteswap bug.
- Study notes: ZA/ZT writes can implicitly initialize state in the kernel; the code carefully distinguishes “zero register contents” from “state absent” to avoid changing architectural state accidentally.
