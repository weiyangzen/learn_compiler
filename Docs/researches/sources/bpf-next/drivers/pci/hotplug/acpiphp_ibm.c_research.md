# Research: sources/bpf-next/drivers/pci/hotplug/acpiphp_ibm.c

Source group: `group-002955-9f6c1f573320`
Grouped report: `Docs/researches/groups/group-002955-9f6c1f573320_research.md`

## `sources/bpf-next/drivers/pci/hotplug/acpiphp_ibm.c`
- Purpose: IBM-specific ACPIPHP extension implementing attention LED control and exporting an ACPI-derived `apci_table` sysfs binary file.
- Important symbols: IBM HIDs `IBM37D0` / `IBM37D4`; ACPI methods `APCI` and `APLS`; `union apci_descriptor`; bin attribute `apci_table`; `ibm_attention_info`.
- Integration role: registers as the sole ACPIPHP attention backend via `acpiphp_register_attention()`, finds the IBM pseudo-device in the ACPI namespace, installs an ACPI notify handler, and exposes concatenated APCI table bytes under `/sys/bus/pci/slots/apci_table`.
- Dependencies: ACPIPHP attention registration API, ACPI namespace walking/evaluation, sysfs binary attributes, and `pci_slots_kset`.
- Risks: APCI parsing trusts firmware-provided variable-length buffers and descriptor layout; `ibm_read_apci_table()` only supports whole-file reads from offset 0; LED state inference is firmware-specific bit decoding.
- Study notes: firmware ABI is central here. The key research path is `ibm_get_table_from_acpi()` plus how slot numbers map to IBM `slot_id` via the APCI table.
