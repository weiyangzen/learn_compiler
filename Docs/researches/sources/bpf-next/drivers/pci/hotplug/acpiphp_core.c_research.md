# Research: sources/bpf-next/drivers/pci/hotplug/acpiphp_core.c

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/acpiphp_core.c`
- Purpose: top-level ACPI PCI hotplug driver entrypoints exposed to the generic `pci_hotplug` core; mostly adapts `struct hotplug_slot_ops` to ACPIPHP internals.
- Important symbols: global module param `acpiphp_disabled`; global `attention_info`; exported `acpiphp_register_attention()` / `acpiphp_unregister_attention()`; slot ops `enable_slot`, `disable_slot`, `set/get_attention_status`, `get_power/latch/adapter_status`.
- Dependencies: Linux PCI hotplug core (`pci_hp_register`, `pci_hp_deregister`), ACPI PHP internals from `acpiphp.h`, and optional platform LED provider via `struct acpiphp_attention_info`.
- Integration role: creates per-slot `struct slot`, binds it to `struct acpiphp_slot`, registers user-visible slot names from `_SUN`/fallback numeric IDs, and delegates real hotplug actions to `acpiphp_enable_slot()` / `acpiphp_disable_slot()`.
- Risks: `attention_info` is a single global callback with minimal coordination; callbacks rely on module refcounting but not stronger synchronization. Power/latch/adapter values are partly synthesized from ACPI `_STA`, explicitly noted as potentially unreliable.
- Study notes: this file is thin glue; most behavior lives in `acpiphp_glue.c` and whatever `acpiphp.h` provides.
