# Research: sources/bpf-next/security/integrity/ima/ima_efi.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_efi.c`
- Supplies architecture-specific policy rules for secure boot environments.
- `sb_arch_rules[]` conditionally appraises `KEXEC_KERNEL_CHECK`, `MODULE_CHECK`, and optionally `POLICY_CHECK`, while always measuring kexec kernel and modules.
- `arch_get_ima_policy()` activates these rules only when `CONFIG_IMA_ARCH_POLICY` is enabled and `arch_get_secureboot()` reports true; it also forcibly enables module and kexec signature enforcement.
- Integration role: `ima_policy.c` imports these strings at boot and converts them into `ima_rule_entry` instances with highest priority for both default and custom policy contexts.
- Study note: behavior depends on other signature subsystems (`CONFIG_KEXEC_SIG`, `CONFIG_MODULE_SIG`, machine keyring support), so the actual rule set is compile-time variable.
