# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cmd.c

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_cmd.c`
Purpose: generic rascore command dispatcher and implementation for common user/manager-visible RAS commands.

Important symbols/configuration:
- Defines interface version `6.0`.
- `rascore_handle_cmd()` dispatches a fixed command map.
- Implemented commands include ECC status, bad-page listing/clearing, error-count reset, CPER snapshot/record export, batch trace snapshot/records, and PSP-triggered error injection.
- `ras_cmd_get_group_bad_pages()` pages bad-page records into fixed-size groups.
- Translation helpers `ras_cmd_translate_soc_pa_to_bank()` and `ras_cmd_translate_bank_to_soc_pa()` adapt UMC address translators.
- `ras_cmd_init()` establishes a device handle via XOR with `RAS_CMD_DEV_HANDLE_MAGIC`.

Dependencies:
- Uses ACA query/reset, UMC bad-page APIs, EEPROM reset APIs, CPER generation, log ring, PSP injection, and user-copy helpers.

Integration role:
- The reusable command engine beneath manager and VF wrappers.

Risks:
- `RAS_CMD_MAX_IN_SIZE` is small and fixed; callers must conform strictly.
- Device-handle generation is simple obfuscation, not authentication.
- Some commands copy variable amounts to userspace and degrade all failures to generic command errors.

Study notes:
- Manager code adds validation and transport, but most command semantics are defined here.
