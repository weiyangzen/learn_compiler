# Research: sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_comp_fixed.c

Source group: `group-001238-af0a61e054e1`
Grouped report: `Docs/researches/groups/group-001238-af0a61e054e1_research.md`

## `sources/bpf-next/drivers/crypto/intel/iaa/iaa_crypto_comp_fixed.c`
Purpose: defines the fixed-Huffman deflate mode used by the IAA compression driver.

Important symbols/configuration:
- `fixed_ll_sym[286]` and `fixed_d_sym[30]`: precomputed literal/length and distance tables for RFC 1951 fixed Huffman mode.
- `init_fixed_mode()`: initializes the AECS compression table state, setting initial CRC/checksum and emitting the fixed-block header bits.
- `iaa_aecs_init_fixed()` / `iaa_aecs_cleanup_fixed()`: register/unregister the `"fixed"` compression mode via the global mode registry.

Dependencies:
- Internal `idxd.h` and `iaa_crypto.h`, especially AECS layout and mode-registration helpers.

Integration role:
- Supplies the only compression mode visible in the provided code, later selected by `IAA_MODE_FIXED` in the main driver.

Risks:
- The Huffman tables and header bit setup are effectively hardware configuration data; silent corruption here would produce invalid deflate streams.
- `num_output_accum_bits` / `output_accum` initialization assumes a specific AECS bitstream encoding contract.

Study notes:
- This file is mostly data plus small registration glue; the actual request execution lives in `iaa_crypto_main.c`.
