# Research: sources/bpf-next/security/apparmor/include/apparmor.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/apparmor.h`
Purpose: global AppArmor class IDs and runtime tunables.

Important symbols/configuration: mediation class constants (`AA_CLASS_*`), exported module flags like `aa_g_audit`, `aa_g_hash_policy`, `aa_g_export_binary`, and compression-level macros that collapse to zstd helpers only when binary export is enabled.

Dependencies/integration: nearly every source file uses class IDs or global flags from here.

Risks: class IDs define ABI-facing behavior for DFA dispatch and audit output; `AA_CLASS_LAST` must stay consistent with label mediation bitmasks.

Study notes: `AA_MIN_CLEVEL/AA_MAX_CLEVEL` become zero when binary export is off, which directly affects filesystem feature reporting.
