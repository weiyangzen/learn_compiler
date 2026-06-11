# Research: sources/bpf-next/arch/Kconfig

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/Kconfig`
- Purpose: shared architecture capability and policy Kconfig layer, included after `arch/$(SRCARCH)/Kconfig`, defining generic arch feature switches, security/toolchain knobs, MMU/page-size options, ABI quirks, and kernel-wide arch contracts.
- Important symbols/config: scheduler topology (`SCHED_SMT`, `SCHED_CLUSTER`, `SCHED_MC`), probing/instrumentation (`KPROBES`, `UPROBES`, `JUMP_LABEL`, `STATIC_CALL_*`), security/toolchain (`STACKPROTECTOR*`, `SHADOW_CALL_STACK`, `LTO*`, `CFI*`, `RELR`, `STRICT_*_RWX`), VM/MMU (`MMU_GATHER_*`, `ARCH_MMAP_RND_BITS*`, `PAGE_SIZE_*`, `VMAP_STACK`), ABI quirks (`CLONE_BACKWARDS*`, `OLD_SIG*`, `COMPAT_32BIT_TIME`).
- Dependencies: many symbols are pure arch capability contracts selected by per-arch Kconfig; includes `kernel/gcov/Kconfig` and `scripts/gcc-plugins/Kconfig`.
- Integration role: this file is the bridge between per-arch declarations and generic code paths. It exposes what generic kernel subsystems may assume from an architecture and what optional compiler/linker features are legal.
- Risks: some options explicitly affect ABI or binary layout (`CFI_ICALL_NORMALIZE_INTEGERS`, page size, function alignment, compat syscall quirks); many `depends on $(cc-option...)`/tool version checks mean buildability and runtime semantics depend on exact toolchain.
- Study notes: separate “capability symbols” (`HAVE_*`, `ARCH_SUPPORTS_*`, `ARCH_HAS_*`) from user-facing policy symbols (`SECCOMP`, `VMAP_STACK`, `LTO_*`, `CFI`); the former are mostly selected by arch code.
