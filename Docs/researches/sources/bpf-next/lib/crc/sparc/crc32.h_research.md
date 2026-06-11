# Research: sources/bpf-next/lib/crc/sparc/crc32.h

Source group: `group-003958-01dd3260ca5b`
Grouped report: `Docs/researches/groups/group-003958-01dd3260ca5b_research.md`

## `sources/bpf-next/lib/crc/sparc/crc32.h`
- Purpose: sparc64 dispatch for CRC32C using the dedicated CRC32C opcode; CRC32 LE/BE remain generic.
- Key symbols: static key `have_crc32c_opcode`; worker `crc32c_sparc64()`; `crc32c_arch()`; init hook `crc32_mod_init_arch()`; optimization reporter.
- Risks/study notes: the fast path requires 8-byte alignment, so prefixes and tails are handled by `crc32c_base()`. Init checks both ELF HWCAP crypto support and ASR26 `CFR_CRC32C`, then logs the optimization choice.
