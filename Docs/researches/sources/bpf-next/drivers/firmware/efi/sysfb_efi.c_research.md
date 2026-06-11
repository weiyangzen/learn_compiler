# Research: sources/bpf-next/drivers/firmware/efi/sysfb_efi.c

Source group: `group-001297-659215880a9a`
Grouped report: `Docs/researches/groups/group-001297-659215880a9a_research.md`

## `sources/bpf-next/drivers/firmware/efi/sysfb_efi.c`
Purpose: EFI framebuffer quirk handling and sysfb linkage for firmware-provided framebuffers. Important pieces are the DMI override table `efifb_dmi_list`, `choose_value()`, Apple/Lenovo/Valve fixup tables, PCI BAR validation in `efifb_set_system()`, DT PCI overlap detection, and `sysfb_apply_efi_quirks()` / `sysfb_set_efifb_fwnode()`. Dependencies: DMI, EFI `screen_info`, PCI, OF PCI range parsing, and sysfb. Integration role: fixes incorrect firmware framebuffer geometry/base and, in DT mode, adds device links so framebuffer reservation order matches the PCI host bridge relationship. Risks/study notes: many quirks are model-specific and some are explicitly guesses; BAR validation only runs when PCI is enabled; width/height swaps intentionally mutate `screen_info` in place.
