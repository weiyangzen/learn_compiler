# Research: sources/binutils-gdb/gold/compressed_output.h

Source group: `group-000430-0f0e2c618fd7`
Grouped report: `Docs/researches/groups/group-000430-0f0e2c618fd7_research.md`

## `sources/binutils-gdb/gold/compressed_output.h`
- Purpose: declares compression/decompression helpers and the `Output_section` subclass used for compressed output sections.
- Important symbols:
  - Free functions `get_uncompressed_size` and `decompress_input_section`.
  - `Output_compressed_section`: constructor stores `General_options`, marks the section as requiring postprocessing, and overrides `set_final_data_size` and `do_write`.
- Dependencies/configuration:
  - Includes `output.h`; depends on `General_options` and ELF flag types.
- Integration role: header exposes the compression machinery to section-building code while hiding the specific zlib/zstd implementation details in the `.cc`.
- Risks:
  - `data_` is declared but not visibly initialized in the constructor here, matching the concern in the implementation.
- Study notes: the design relies on the standard `Output_section` “postprocessing buffer” path rather than compressing incrementally during input merge.
