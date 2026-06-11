# Research: sources/bpf-next/lib/crc/gen_crc64table.c

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/gen_crc64table.c`
- Purpose: host-side generator for `crc64table.h`, producing ECMA-182 and NVMe CRC64 tables.
- Key symbols: `generate_reflected_crc64_table()`, `generate_crc64_table()`, `output_table()`, `print_crc64_tables()`, `main()`.
- Risks/study notes: the generator encodes the difference between reflected NVMe and non-reflected ECMA tables explicitly; this separation is crucial because the runtime implementations assume exact table polarity/order. Generated output also injects cacheline-alignment attributes.
