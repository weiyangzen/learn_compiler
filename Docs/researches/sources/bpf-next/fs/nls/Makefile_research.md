# Research: sources/bpf-next/fs/nls/Makefile

Source group: `group-003625-88b430ffa21e`
Grouped report: `Docs/researches/groups/group-003625-88b430ffa21e_research.md`

## `sources/bpf-next/fs/nls/Makefile`
- Purpose: maps each `CONFIG_NLS*` symbol to the corresponding built object(s) in `fs/nls/`.
- Important symbols/configuration: `obj-$(CONFIG_NLS) += nls_base.o`; one-line mappings for DOS, ISO-8859, KOI8, UTF-8, and Mac encodings; some configs produce multiple objects, e.g. `CONFIG_NLS_CODEPAGE_932` builds both `nls_cp932.o` and `nls_euc-jp.o`.
- Dependencies: driven entirely by Kconfig symbols declared in `fs/nls/Kconfig`.
- Integration role: this is the build-time glue from configuration to loadable or built-in charset modules.
- Risks: naming is not always one-to-one with the config symbol (`NLS_ISO8859_8` builds `nls_cp1255.o`), so consumers should not infer module filenames directly from Kconfig names.
- Study notes: when researching a charset backend, start here to confirm the exact object filename and whether one option expands to multiple translation modules.
