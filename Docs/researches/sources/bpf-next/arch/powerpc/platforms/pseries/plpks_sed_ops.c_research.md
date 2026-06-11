# Research: sources/bpf-next/arch/powerpc/platforms/pseries/plpks_sed_ops.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/plpks_sed_ops.c`
- Purpose: bridges Linux SED Opal key storage to PLPKS objects.
- Key symbols/config: `plpks_init_var()` maps key names into PLPKS label/component conventions, including a special mangled label for `opal-boot-pin`; `sed_read_key()` reads `struct plpks_sed_object_data`, while `sed_write_key()` rewrites that structure then removes and recreates the object.
- Dependencies/integration/risk: depends on PLPKS availability and `linux/sed-opal-key.h`. Study notes: payload format is fixed-width and endian-tagged; write path does not visibly bound-check `keylen` against `data.key[32]`, so callers’ length discipline matters.
