# Research: sources/bpf-next/arch/powerpc/kernel/align.c

Source group: `group-000818-68641e91671a`
Grouped report: `Docs/researches/groups/group-000818-68641e91671a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/align.c`
- Purpose: PowerPC alignment-exception handler. It fetches the faulting instruction, classifies it, and either emulates the access or returns an error that drives `SIGBUS`/fault handling.
- Important symbols: `struct aligninfo`, `spe_aligninfo[]`, `emulate_spe()`, `fix_alignment()`, flag bits `LD/ST/SE/SW/E4/E8`. `CONFIG_SPE` gates a separate emulation path for Book-E SPE vector loads/stores.
- Dependencies: instruction decoding via `ppc_inst_*`, `analyse_instr()`, `emulate_loadstore()`, `emulate_dcbz()`, `cpu_has_feature()`, `user_mode()`, and `unsafe_get_user/unsafe_put_user` guarded by scoped user-access helpers.
- Integration role: sits on the trap path; `fix_alignment()` is the central dispatcher for unaligned accesses, special-casing little-endian instruction fetch, SPE opcode `0x4`, ISA 3.0 copy/paste rejection, and atomic `lwarx/stwcx.`-style operations.
- Risks/study notes: endian handling is subtle (`MSR_LE`, instruction byte-swap, SPE swizzle flags); SPE emulation is user-mode only and returns `-EINVAL/-EFAULT/-EIO` with distinct meanings; `return 1` means “handled” when lower layers return `0`, so callers must respect this inverted success convention.
