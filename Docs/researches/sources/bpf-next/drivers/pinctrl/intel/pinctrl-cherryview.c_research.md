# Research: sources/bpf-next/drivers/pinctrl/intel/pinctrl-cherryview.c

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/intel/pinctrl-cherryview.c`
- Purpose: Full Cherryview/Braswell pinctrl/GPIO driver with custom register access, pinmux, pinconf, GPIO IRQ routing, ACPI MMIO address-space handler, and suspend/resume handling.
- Important symbols/config: CHV pad register definitions (`CHV_PADCTRL0/1`, `CHV_INTSTAT`, `CHV_INTMASK`), four per-UID SoC blocks (`southwest`, `north`, `east`, `southeast`), shared `chv_lock` due to silicon erratum, and custom IRQ line bookkeeping in `intel_community_context.intr_lines`.
- Dependencies/integration: uses generic Intel grouping helpers for tables but custom runtime logic for mux/config/GPIO; installs an ACPI address space handler per community `acpi_space_id`, and probes through ACPI HID `"INT33FF"`.
- Risks: several firmware-compatibility quirks are embedded, including DMI-based IRQ-domain masking behavior and tolerance for BIOS-programmed interrupt routing. Locked pads (`CFGLOCK`) sharply limit what software may change and cause `-EBUSY` in multiple paths.
- Study notes: unlike table-only Intel files, this one is register-model specific; key behaviors to follow are GPIO-mode transitions, interrupt-line remapping when BIOS picked conflicting lines, and the suspend/resume path that restores pad state while respecting locked pads.
