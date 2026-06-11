# Research: sources/bpf-next/include/linux/rslib.h

Source group: `group-003808-17c3880adc80`
Grouped report: `Docs/researches/groups/group-003808-17c3880adc80_research.md`

## `sources/bpf-next/include/linux/rslib.h`
Purpose: public API for the generic Reed-Solomon codec library. Important symbols: `struct rs_codec`, `struct rs_control`, encode/decode entry points for 8-bit and 16-bit data widths, `init_rs_gfp()`, `init_rs_non_canonical()`, `free_rs()`, and inline `rs_modnn()`.
Dependencies/integration: used by ECC-capable subsystems; configuration gates which encoder/decoder variants are available. Risks/study notes: callers must match symbol width/polynomial/root parameters correctly; `rs_modnn()` embodies Galois-field-specific reduction, not normal modulo arithmetic.
