# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_ras.h

Source group: `group-001241-67a585214380`
Grouped report: `Docs/researches/groups/group-001241-67a585214380_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_gen4_ras.h`
Purpose: defines the very large Gen4 RAS register map, bit masks, and exported init prototype. Important symbols: ERRSOU0-3 masks, AE/CPP/TI/RI/SSM/ARAM/ATU register offsets, per-error bit classifications, and `adf_gen4_init_ras_ops()`. Dependencies: Linux `BIT/GENMASK` macros and `struct adf_ras_ops`. Integration role: hardware contract used by `adf_gen4_ras.c` for both programming enable masks and decoding fault status. Risks/study notes: many comments encode semantic classification of bits into fatal/uncorrectable/correctable groups; review of actual silicon docs would focus here first.
