# Research: sources/bpf-next/arch/arm/plat-orion/include/plat/mpp.h

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/include/plat/mpp.h`
Purpose: interface and encoding macros for Orion MPP (multi-purpose pin) configuration.

Important symbols/configuration: `MPP_NUM`, `MPP_SEL`, `GENERIC_MPP`, `MPP_INPUT_MASK`, `MPP_OUTPUT_MASK`, and `orion_mpp_conf()`.

Dependencies: callers are expected to construct encoded MPP entries, possibly with extra variant bits layered on top by SoC-specific headers.

Integration role: `orion_mpp_conf()` decodes these descriptors, programs mux registers, and synchronizes GPIO-validity state with `gpio.c`.

Risks: the encoding is bit-packed and manually extended by variants, so incorrect masks can silently program invalid mux settings. `GENERIC_MPP` only covers generic pin number/select/input/output semantics.

Study notes: understand this header before reading `mpp.c`; the encoded list format drives the whole MPP configuration loop.
