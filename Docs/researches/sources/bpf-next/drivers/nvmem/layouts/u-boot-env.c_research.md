# Research: sources/bpf-next/drivers/nvmem/layouts/u-boot-env.c

Source group: `group-002938-09f6b64b08d6`
Grouped report: `Docs/researches/groups/group-002938-09f6b64b08d6_research.md`

## `sources/bpf-next/drivers/nvmem/layouts/u-boot-env.c`
Purpose: parses U-Boot environment blobs in single, redundant, or Broadcom-wrapped formats and exports variables as NVMEM cells.

Important symbols: packed image structs define CRC/data offsets per format; `u_boot_env_parse()` reads the whole device or `env-size`, validates CRC32, then calls `u_boot_env_parse_cells()` to split `key=value` strings. `ethaddr` gets MAC-address post-processing.

Dependencies/integration: shared parser is exported with `u_boot_env_parse()`, and the layout-driver probe selects format via OF match data.

Risks/study notes: parser NUL-terminates the last byte of the buffer before walking variables. It does not validate every variable shape beyond finding `'='`. Different wire formats only change header offsets, not the variable parsing model.
