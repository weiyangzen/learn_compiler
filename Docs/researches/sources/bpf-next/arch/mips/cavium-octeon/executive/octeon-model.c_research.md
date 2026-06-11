# Research: sources/bpf-next/arch/mips/cavium-octeon/executive/octeon-model.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cavium-octeon/executive/octeon-model.c`
- Purpose: decodes Octeon chip ID plus fuse state into a human-readable model string and feature bits.
- Important symbols: exported `__octeon_feature_bits`; fuse reader `cvmx_fuse_read_byte`; formatting helpers `octeon_model_get_string_buffer` and `octeon_model_get_string`.
- Dependencies/config: reads many fuse/CSR registers (`MIO_FUS_*`, `L2D_FUS3`, `MIO_FUS_PDF`), queries `cvmx_octeon_num_cores` and `octeon_get_clock_rate`, and uses `OCTEON_IS_MODEL` to resolve family-specific exceptions.
- Integration role: builds strings like `CN...p...-...-...` for system identification and sets crypto capability based on fuse state.
- Risks: large table/branch decoder with many family-specific exceptions; model naming can be overridden by fuse-programmed numbers/suffixes; static output buffer in `octeon_model_get_string` is not reentrant.
- Study notes: the decoding logic uses both core count and fuse-disable bits; pass numbering is inconsistent across families and is patched manually per family block.
