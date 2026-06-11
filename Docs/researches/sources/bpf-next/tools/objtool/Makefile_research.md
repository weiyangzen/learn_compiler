# Research: sources/bpf-next/tools/objtool/Makefile

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/objtool/Makefile`
- Purpose: host-tool build system for `objtool`, including optional ORC, KLP, and disassembler support detection.
- Important config: architecture-gated `BUILD_ORC`/`ARCH_HAS_KLP`; feature probes for `libxxhash`, `libelf`, and `libopcodes`; `OBJTOOL_CFLAGS`/`OBJTOOL_LDFLAGS`; separate `libsubcmd` output tree; always built with host compiler/toolchain overrides.
- Dependencies: kernel tool build includes, host pkg-config, `libsubcmd`, `fixdep`, ELF/binutils libraries, generated feature files.
- Integration role: orchestrates a nontrivial host-side binary build with optional capabilities enabled by available libraries and architecture.
- Risks/study notes: many behaviors depend on host library availability and package metadata; silent feature probing can change resulting binary capabilities across environments. Clean rules aggressively remove generated intermediates under `$(OUTPUT)`.
