# Research: sources/bpf-next/drivers/firmware/samsung/exynos-acpm-pmic.c

Source group: `group-001298-064c2c9fb726`
Grouped report: `Docs/researches/groups/group-001298-064c2c9fb726_research.md`

## `sources/bpf-next/drivers/firmware/samsung/exynos-acpm-pmic.c`
- Purpose: ACPM PMIC helper layer for register read/write/update and bulk operations.
- Important symbols: bitfields for channel/type/register and return/mask/value/function fields; `enum exynos_acpm_pmic_func`; helpers for command init; public ops `acpm_pmic_read_reg`, `bulk_read`, `write_reg`, `bulk_write`, `update_reg`.
- Dependencies/integration: uses shared `acpm_do_xfer()` transport and interprets returned status via `acpm_pmic_to_linux_err()`.
- Behavior: commands are 4-word packets, with bulk transfers packing up to 8 bytes across `cmd[2]` and `cmd[3]`.
- Risks: fixed `ACPM_PMIC_BULK_MAX_COUNT` and positional packing make this protocol brittle to firmware changes; Linux error mapping is sparse and unknown firmware statuses become `-EIO`.
- Study notes: bulk packing helpers (`acpm_pmic_set_bulk/get_bulk`) are the main protocol detail to remember.
