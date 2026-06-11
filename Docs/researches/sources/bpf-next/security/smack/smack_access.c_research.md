# Research: sources/bpf-next/security/smack/smack_access.c

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/smack/smack_access.c`
Purpose: core Smack label/rule management, access checking, audit logging, label parsing/import, secid translation, NetLabel population, and privilege gating.

Important symbols/configuration: predefined labels `smack_known_huh`, `hat`, `star`, `floor`, `web`; `smk_access_entry()` searches explicit rules; `smk_access()` implements the main special-case and rule-based decision logic; `smk_tskacc()` and `smk_curacc()` layer task rules and capability override; `smk_parse_label_len()`, `smk_parse_smack()`, `smk_import_entry()`, and `smk_import_valid_label()` manage canonical shared labels; `smack_populate_secattr()` creates NetLabel metadata; `smack_privileged_cred()` enforces `onlycap` restrictions. `CONFIG_SECURITY_SMACK_BRINGUP` and `CONFIG_AUDIT` materially change behavior and logging.

Dependencies: `smack.h`, kernel list/RCU/mutex primitives, fs/sched APIs, capabilities, and NetLabel category helpers.

Integration role: principal Smack enforcement engine for subject/object access and label canonicalization. Other Smack hooks consume these helpers rather than reimplementing rule logic.

Risks: security decisions mix hardcoded label semantics with explicit rules; order matters. Pointer equality on canonical labels is intentional and required for fast path correctness. Label import never deletes entries, so label set growth is monotonic. Bringup mode can return positive nonzero statuses that mean “allowed but noteworthy,” which callers must interpret correctly.

Study notes: the best entry sequence is `smk_access()`, then `smk_tskacc()`, then label import functions. The hardcoded semantics for `"*"`, `"@"`, `"^"`, and `"_"` are the key to understanding why some accesses bypass ordinary rule lookup.
