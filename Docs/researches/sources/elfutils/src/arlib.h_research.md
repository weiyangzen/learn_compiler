# Research: sources/elfutils/src/arlib.h

Source group: `group-004718-965653efca9d`
Grouped report: `Docs/researches/groups/group-004718-965653efca9d_research.md`

## `sources/elfutils/src/arlib.h`
Purpose: public interface and shared constants/types for archive symbol-table support code.

Important symbols/configuration:
- Exports `arlib_deterministic_output`, `arlib_argp_children`, and global `symtab`.
- `MAX_AR_NAME_LEN`: archive header inline-name limit minus trailing `/`.
- `AR_HDR_WORDS`: number of `uint32_t` words occupying `struct ar_hdr`.
- `le_bswap_32`: endian helper for archive symbol table word encoding.
- `struct arlib_symtab`: owns symbol-offset/name and long-name obstacks plus finalized pointers/lengths.
- Function prototypes for init/finalize/fini and symbol/long-name insertion.

Dependencies/integration:
- Included by `ar.c`, `arlib.c`, `arlib2.c`, and other archive-related tools.
- Couples archive tooling to `libelf`, `obstack`, `<ar.h>`, and host endianness headers.

Risks:
- Header exposes mutable global state (`symtab`, `arlib_deterministic_output`), so library use is not reentrant/thread-safe.
- `le_bswap_32` naming is slightly counterintuitive: on little-endian it swaps, implying archive table words are stored big-endian-like relative to host representation; readers need to follow usage carefully instead of trusting the macro name.

Study notes:
- Read alongside `arlib.c`; this header mainly documents the binary-format assumptions and shared state model.
