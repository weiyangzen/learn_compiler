# Research: sources/bpf-next/samples/acrn/Makefile

Source group: `group-004178-c24caf4d9b10`
Grouped report: `Docs/researches/groups/group-004178-c24caf4d9b10_research.md`

## `sources/bpf-next/samples/acrn/Makefile`
Very small standalone build recipe for the ACRN VM sample: links `vm-sample` from `vm-sample.o` and `payload.o`, and builds `payload.o` with a linker script (`payload.ld`) from `guest16.o`. It depends directly on `CC`, `LD`, and local artifacts rather than Kbuild abstractions. Integration-wise it builds a userspace helper plus embedded guest payload image. Risk is minimal robustness: `clean` uses plain `rm`, and success assumes the payload/linker-script pieces exist and match the host toolchain.
