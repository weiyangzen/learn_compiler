# Research: sources/bpf-next/arch/powerpc/include/asm/plpks.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/plpks.h`
Purpose: public interface and constants for the pSeries Platform Keystore (PLPKS).

Important symbols/configuration: enabled by `CONFIG_PSERIES_PLPKS`; defines policy flags (`PLPKS_IMMUTABLE`, `PLPKS_SIGNEDUPDATE`, etc.), algorithm flags (`PLPKS_ALG_RSA2048/4096`), size limits, timeouts, and data structures `plpks_var`, `plpks_var_name`, `plpks_var_name_list`.

Dependencies: Linux basic types/list/kobject headers; callers interact through declared APIs for read/write/remove, signed update, FDT population, sysfs softlink creation, and wrapping-key operations.

Integration role: exposes the keystore capability surface to platform, firmware-variable, and config-export code without embedding implementation details here.

Risks: fallback stubs are asymmetric: some functions return harmless defaults, others invoke `BUILD_BUG()`, so misuse in disabled configurations is intentionally compile-breaking rather than runtime-safe.

Study notes: ownership and OS metadata are explicit fields rather than inferred; maximum data/name sizes are fixed here, which likely shape userspace-visible limits elsewhere.
