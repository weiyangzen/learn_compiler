# Research: sources/bpf-next/scripts/kconfig/confdata.c

Source group: `group-004188-4070d1a51504`
Grouped report: `Docs/researches/groups/group-004188-4070d1a51504_research.md`

## `sources/bpf-next/scripts/kconfig/confdata.c`
Purpose: read, validate, compare, and write `.config`, `auto.conf`, generated headers, rust `--cfg` files, and dependency touch files. Important functions include `conf_read_simple()/conf_read()`, symbol-value parsing via `conf_set_sym_val()`, writers `conf_write_defconfig()`, `conf_write()`, `conf_write_autoconf()`, plus helper logic for directory creation, file identity checks, message callbacks, and dependency touching. Dependencies are libc, `mmap`, `xalloc.h`, and the Kconfig core from `internal.h`/`lkc.h`. Integration role: this is the persistence layer between in-memory symbol state and all generated configuration artifacts used by the build. Risks/study notes: `is_same()` mmaps files but never unmaps them, parsing behavior differs between user configs and `auto.conf`, and many behaviors are controlled by environment variables such as `KCONFIG_CONFIG`, `KCONFIG_AUTOCONFIG`, `KCONFIG_WERROR`, and `KCONFIG_OVERWRITECONFIG`.
