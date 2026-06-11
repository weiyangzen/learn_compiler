# Research: sources/binutils-gdb/include/ctf-api.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/ctf-api.h`
- Purpose: full public API for `libctf`, covering CTF archive/dictionary opening, querying, iteration, mutation, linking, writeout, and error handling.
- Important symbols/configuration: opaque handles `ctf_dict_t`, `ctf_archive_t`, `ctf_id_t`; section carrier `ctf_sect_t`; linker symbol descriptor `ctf_link_sym_t`; link flags `CTF_LINK_*`; root/non-root flags `CTF_ADD_*`; iterator handle `ctf_next_t`; extensive error namespace via `_CTF_ERRORS` and `ECTF_*`; callback typedef families for visits/iteration/linking/dumping.
- Dependencies: includes `sys/types.h`, `inttypes.h`, public format header `ctf.h`, and `zlib.h`; optionally interoperates with opaque `struct bfd`.
- Integration role: this is the main external contract for debuggers, linkers, and other tooling to read `.ctf`, compose dynamic type graphs, deduplicate/link multiple inputs, attach symtab/string-table data, and serialize dictionaries or archives.
- Risks: API is large and stateful; many functions return sentinel values plus out-of-band errors, so callers must consistently use `ctf_errno`/`errp`; some features require BFD-backed builds; archive/dict parent-child relationships and symbol-table endianness are easy misuse points; several interfaces transfer ownership implicitly via allocated buffers/strings.
- Study notes: organize the API mentally into six clusters: opening/closing, querying/iteration, creation/mutation, snapshot/rollback, writeout, and linker integration. The linker path (`ctf_link_*`) is especially central for binutils integration.
