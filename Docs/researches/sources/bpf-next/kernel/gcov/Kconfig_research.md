# Research: sources/bpf-next/kernel/gcov/Kconfig

Source group: `group-003914-ecf58faf978d`
Grouped report: `Docs/researches/groups/group-003914-ecf58faf978d_research.md`

## `sources/bpf-next/kernel/gcov/Kconfig`
- Purpose: Kconfig surface for GCOV-based kernel profiling.
- Important symbols/config: `GCOV_KERNEL`, `ARCH_HAS_GCOV_PROFILE_ALL`, and `GCOV_PROFILE_ALL`; dependencies include `DEBUG_FS` and either `!ARCH_WANTS_NO_INSTR` or compiler support for `no_profile_fn_attr`.
- Dependencies: Kconfig feature gating, debugfs availability, compiler-family capabilities, and per-Makefile `GCOV_PROFILE*` knobs described in help text.
- Integration role: enables the gcov runtime in `kernel/gcov/` and defines how global or per-file profiling is requested from build rules.
- Risks: profiling entire kernel increases image size and runtime cost; help text warns that profiling non-linked files can cause linker errors. `GCOV_PROFILE_ALL` is intentionally architecture-gated.
- Study notes: the help text is operationally important: it documents the per-file and per-directory kbuild variables that activate or suppress instrumentation.
