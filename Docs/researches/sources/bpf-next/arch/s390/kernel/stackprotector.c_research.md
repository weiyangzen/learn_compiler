# Research: sources/bpf-next/arch/s390/kernel/stackprotector.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/stackprotector.c`
- Patches compiled stack-protector references so the guard comes from lowcore stack canary storage instead of a fixed `__stack_chk_guard` address.
- Central routine `__stack_protector_apply()` walks a linker-generated table (`__stack_protector_loc` entries from the kernel linker script) and rewrites `LARL/LGRL` RIL instructions into `LLILF` with `__LC_STACK_CANARY` or `LOWCORE_ALT_ADDRESS` offset.
- `vaddress_to_insn()`/`insn_to_vaddress()` abstract decompressor-vs-runtime address translation; `stack_protector_verify()` enforces expected opcode forms before patching.
- Decompressor support (`__DECOMPRESSOR`, `__stack_protector_apply_early()`) lets early boot patch the image before DAT is enabled.
- Dependencies: `s390_kernel_write()`, lowcore relocation state, linker-provided `vmlinux.stack_prot_start/end`.
- Risks/study notes: correctness depends on compiler emitting only the expected RIL instruction shapes; unexpected opcodes panic in decompressor mode; this is ABI/tooling-sensitive because it rewrites machine code in-place.
