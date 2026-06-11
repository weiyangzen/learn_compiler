# Research: sources/bpf-next/drivers/firmware/efi/reboot.c

Source group: `group-001296-1034ce7b47ad`
Grouped report: `Docs/researches/groups/group-001296-1034ce7b47ad_research.md`

## `sources/bpf-next/drivers/firmware/efi/reboot.c`
- Purpose: EFI runtime reset/poweroff implementation and shutdown-handler registration.
- Important symbols/config: `efi_reboot()`, weak `efi_poweroff_required()`, `efi_power_off()`, `efi_shutdown_init()`, global quirk `efi_reboot_quirk_mode`.
- Dependencies: EFI runtime `reset_system`, capsule-update reset requirements, sys-off framework.
- Integration role: kernel reboot/poweroff path when EFI runtime reset support is available.
- Risks/study notes: capsule updates can force a different reset mode than requested; poweroff handler is only registered when the platform says it is required.
