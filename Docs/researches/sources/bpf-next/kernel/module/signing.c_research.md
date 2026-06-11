# Research: sources/bpf-next/kernel/module/signing.c

Source group: `group-003922-40f6d4a308d6`
Grouped report: `Docs/researches/groups/group-003922-40f6d4a308d6_research.md`

## `sources/bpf-next/kernel/module/signing.c`
- Purpose: enforce and expose module signature verification policy.
- Important symbols: module parameter `module.sig_enforce`, exported `is_module_sig_enforced()`, `set_module_sig_enforced()`, `mod_verify_sig()`, `module_sig_check()`.
- Behavior: detects signature marker, strips trailer, validates `struct module_signature`, verifies PKCS#7 against the secondary keyring, marks `info->sig_ok`, and decides whether missing/unsupported keys are fatal based on enforcement/lockdown policy.
- Dependencies/integration: called very early in `load_module()` before ELF parsing; delegates low-level trailer sanity to `module_signature.c`.
- Risks/study notes: “mangled” modules loaded with ignore-version/vermagic flags are rejected from signature validation because the signed bytes no longer match.
