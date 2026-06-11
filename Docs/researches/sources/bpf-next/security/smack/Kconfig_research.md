# Research: sources/bpf-next/security/smack/Kconfig

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/smack/Kconfig`
Purpose: Kconfig toggles for the Smack LSM and its optional features.

Important symbols/configuration: `CONFIG_SECURITY_SMACK` is the root option; it selects `NETLABEL` and `SECURITY_NETWORK` and depends on `NET`, `INET`, and `SECURITY`. Optional features are `CONFIG_SECURITY_SMACK_BRINGUP`, `CONFIG_SECURITY_SMACK_NETFILTER`, and `CONFIG_SECURITY_SMACK_APPEND_SIGNALS`.

Dependencies: build-time dependencies on networking and netfilter features.

Integration role: these options directly control code paths visible in `smack.h` and `smack_access.c`, especially bringup-mode behavior, secmark labeling, and signal access semantics.

Risks: toggles change security semantics, not just instrumentation. `APPEND_SIGNALS` redefines how signal delivery is mediated; `BRINGUP` allows/reporting behavior that affects audit and rule interpretation.

Study notes: this file explains several preprocessor branches that appear later in Smack headers and access checks.
