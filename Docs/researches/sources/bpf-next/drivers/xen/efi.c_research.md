# Research: sources/bpf-next/drivers/xen/efi.c

Source group: `group-003518-17d3293f636f`
Grouped report: `Docs/researches/groups/group-003518-17d3293f636f_research.md`

## `sources/bpf-next/drivers/xen/efi.c`
- Purpose: implements EFI runtime-service shims over Xen platform hypercalls for paravirtualized EFI environments.
- Important symbols/config: many `xen_efi_*` wrappers (`get_time`, variables, capsule APIs, reset), `xen_efi_runtime_setup()`, `efi_mem_desc_lookup()`, and `xen_efi_config_table_is_usable()`.
- Dependencies/integration: Xen platform firmware-info/runtime-call ABI, global `efi` ops table, Xen reboot helpers, EFI runtime version checks.
- Risks: guest-handle setup and structure layout compatibility are critical; some services are unsupported below EFI 2.0; `efi_mem_desc_lookup()` warns but still fills `out_md` after failed hypercall, so callers rely on Xen behaving sanely.
- Study notes: this file is mostly ABI marshalling. `INIT_EFI_OP()` plus `efi_data(op)` is the recurring pattern.
