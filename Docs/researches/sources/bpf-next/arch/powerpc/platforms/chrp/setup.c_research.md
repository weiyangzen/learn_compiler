# Research: sources/bpf-next/arch/powerpc/platforms/chrp/setup.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/chrp/setup.c`
Purpose: main CHRP machine definition and platform bring-up.

Important symbols/configuration: `_chrp_type`, `define_machine(chrp)`, `chrp_setup_arch()`, IRQ discovery (`chrp_find_openpic`, `chrp_find_8259`, `chrp_init_IRQ`), CPU info printing, Pegasos console fixup, LongTrail Super I/O fixups, and briq restart path.

Dependencies: RTAS, MPIC, i8259, Hydra, OF tree, `chrp_find_bridges()`, RTC/NVRAM helpers, SMP ops when enabled.

Integration role: this is the top-level orchestration layer for CHRP boot: classifies machine model strings, installs firmware hooks, probes interrupt controllers, discovers PCI, and registers machine callbacks.

Risks: significant reliance on OF model strings and missing-device-tree workarounds. Interrupt setup has multiple fallback paths, including polling/no intack cases. `chrp_init()` uses `/chosen/linux,stdout-path` and name/type heuristics that may mis-detect serial consoles on odd firmware.

Study notes: read alongside `Kconfig` and `pci.c`. `_chrp_type` drives later ATA quirks and restart logic; `define_machine` is the canonical interface summary.
