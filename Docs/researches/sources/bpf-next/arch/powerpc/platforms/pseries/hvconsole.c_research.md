# Research: sources/bpf-next/arch/powerpc/platforms/pseries/hvconsole.c

Source group: `group-000849-c2efef339f51`
Grouped report: `Docs/researches/groups/group-000849-c2efef339f51_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/hvconsole.c`
- Purpose: simple LPAR virtual terminal console I/O wrappers.
- Important symbols/config: `hvc_get_chars()` issues `H_GET_TERM_CHAR` and copies two returned 64-bit payload words into the caller buffer; `hvc_put_chars()` issues `H_PUT_TERM_CHAR` with up to `MAX_VIO_PUT_CHARS`.
- Dependencies/integration: exported for generic HVC/console code; relies on `plpar_hcall()`/`plpar_hcall_norets()` and endian conversions.
- Risks/study notes: caller buffer assumptions are strict: transmit buffer must be at least 16 bytes, and receive path treats it as two `unsigned long` words. Busy on write is surfaced as `-EAGAIN`; read converts non-success to zero bytes rather than a negative errno.
