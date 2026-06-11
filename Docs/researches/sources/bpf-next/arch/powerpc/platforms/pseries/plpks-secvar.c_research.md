# Research: sources/bpf-next/arch/powerpc/platforms/pseries/plpks-secvar.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/plpks-secvar.c`
- Purpose: plugs PLPKS-backed secure-variable operations into the platform secvar layer, selecting static vs dynamic key-management mode.
- Key symbols/config: `plpks_get_variable()` / `plpks_set_variable()` convert UTF-8 names to UTF-16LE `plpks_var` names, use `plpks_read_os_var()` / `plpks_signed_update_var()`, and treat the first 8 bytes of write payload as big-endian signed-update flags. Mode detection comes from firmware variable `SB_VERSION`, and exported format strings are synthesized as `ibm,plpks-sb-vN`.
- Dependencies/integration/risk: depends on `asm/secvar.h`, `asm/plpks.h`, UTF conversion, and `set_secvar_ops()`. Study notes: write path preserves PLPKS-specific error codes while read path normalizes most failures to `-EIO`; variable allowlists differ between static and dynamic modes.
