# Research: sources/bpf-next/lib/crc/x86/crc32.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/x86/crc32.h`
- Purpose: x86 dispatch for CRC32 LE and CRC32C using hardware CRC32 instructions, PCLMUL, and optionally VPCLMUL AVX-512.
- Key symbols: static keys `have_crc32`, `have_pclmulqdq`, `have_vpclmul_avx512`; `crc32_le_arch()`, `crc32c_arch()`, `crc32_mod_init_arch()`, `crc32_optimizations_arch()`, plus `crc32c_x86_3way()` and inline scalar CRC32 instruction loop.
- Risks/study notes: CRC32 LE uses the generic PCLMUL dispatcher, while CRC32C has a more complex policy: scalar CRC32 instructions for short/unsuitable contexts, 3-way or AVX-512 PCLMUL for long x86_64 inputs. BE CRC32 is not accelerated on x86 in this subset.
