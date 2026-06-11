# Research: sources/bpf-next/arch/alpha/Makefile

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/Makefile`
- Purpose: Alpha arch makefile defining arch-specific compiler/linker flags, boot image targets, and header-generation hook.
- Important symbols/config: `NM := $(NM) -B`, `LDFLAGS_vmlinux := -static -N`, `CHECKFLAGS += -D__alpha__`, `cflags-y` with `-mno-fp-regs`, `-ffixed-8`, `-Wa,-mev6`, CPU-tuned `-mcpu`/`-mtune` per `CONFIG_ALPHA_*`, `libs-y += arch/alpha/lib/`.
- Dependencies: driven by `CONFIG_ALPHA_EV56`, `CONFIG_ALPHA_EV6`, `CONFIG_ALPHA_EV67`, `CONFIG_ALPHA_GENERIC`, `CONFIG_ALPHA_POLARIS`, `CONFIG_ALPHA_SX164`.
- Integration role: injects Alpha ISA/assembler constraints into the global build and defines default `all boot` as `arch/alpha/boot/vmlinux.gz`; also delegates syscall header generation via `archheaders`.
- Risks: CPU/assembler flags are ABI/codegen critical; `-mno-fp-regs` and fixed register usage imply boot/runtime code assumptions. The arch makefile also exports `LIBS_Y` for boot linker scripts.
- Study notes: pair this with `arch/alpha/boot/Makefile`; this file defines the arch-wide compile model, while boot-specific image assembly happens below.
