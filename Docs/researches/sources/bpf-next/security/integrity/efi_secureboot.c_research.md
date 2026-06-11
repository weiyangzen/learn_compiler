# Research: sources/bpf-next/security/integrity/efi_secureboot.c

Source group: `group-004194-e3b77e7bca17`
Grouped report: `Docs/researches/groups/group-004194-e3b77e7bca17_research.md`

## `sources/bpf-next/security/integrity/efi_secureboot.c`
Purpose: queries and caches EFI secure boot state for integrity policy decisions.

Important symbols/configuration:
- `get_sb_mode()` asks EFI runtime services for secure boot mode and logs enabled/disabled/unknown.
- `arch_get_secureboot()` lazily initializes from `arch_efi_boot_mode` or EFI query and returns boolean enabled/disabled.

Dependencies:
- Depends on EFI runtime support, architecture override `arch_efi_boot_mode`, and secure boot helpers.

Integration role:
- Used by integrity/EVM init paths to suppress insecure modes such as `evm=fix` under secure boot.

Risks:
- Comments explicitly warn against calling too early; EFI queries can hang if invoked at the wrong init stage.

Study notes:
- Result is cached after first evaluation.
