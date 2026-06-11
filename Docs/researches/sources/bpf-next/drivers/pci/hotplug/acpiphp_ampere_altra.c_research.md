# Research: sources/bpf-next/drivers/pci/hotplug/acpiphp_ampere_altra.c

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/hotplug/acpiphp_ampere_altra.c`
- Purpose: Ampere Altra-specific ACPI hotplug extension that implements attention LED control by issuing SMCCC firmware calls.
- Important symbols/config: firmware protocol constants (`HANDLE_OPEN`, `REQUEST`, `LED_CMD`, `LED_ATTENTION`, `LED_SET_*`), cached UUID words in `led_service_id[]`, and the registered `acpiphp_attention_info` callbacks.
- Dependencies/integration: platform driver binds ACPI ID `AMPC0008`, reads a `uuid` property from firmware, then registers with the generic ACPI hotplug layer via `acpiphp_register_attention()`; runtime LED control uses `pcie_find_root_port()` and `arm_smccc_smc()`.
- Risks/study notes: only `set_attn` is implemented and `get_attn` always fails with `-EINVAL`; firmware interface is hardcoded and opaque, with all failures normalized to `-ENODEV`, so diagnosing platform issues will require firmware-side knowledge or trace instrumentation.
