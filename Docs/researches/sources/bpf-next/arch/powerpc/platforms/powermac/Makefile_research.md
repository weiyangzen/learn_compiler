# Research: sources/bpf-next/arch/powerpc/platforms/powermac/Makefile

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powermac/Makefile`
Purpose: build composition for PowerMac platform code.

Important symbols/configuration: special CFLAGS for `bootx_init.o` (`-fPIC`, no stack protector, optional tracing disable/KASAN tweaks), core object list, conditional `nvram.o`, `bootx_init.o` only on PPC32, and `smp.o` with `CONFIG_SMP`.

Dependencies: multiple config symbols.

Integration role: identifies early-boot object special treatment and core PowerMac platform surface.

Risks: early boot object must remain instrumentation-safe; the Makefile explicitly enforces that.

Study notes: the build flags are part of the ABI for `bootx_init.c` relocation logic.
