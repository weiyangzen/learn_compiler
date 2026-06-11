# Research: sources/bpf-next/net/psp/psp-nl-gen.c

Source group: `group-004122-11dc7a67c733`
Grouped report: `Docs/researches/groups/group-004122-11dc7a67c733_research.md`

## `sources/bpf-next/net/psp/psp-nl-gen.c`
Purpose: auto-generated generic-netlink policy and op table for the PSP management API.

Important symbols/configuration:
- Defines `nla_policy` arrays for nested keys, device get/set, key rotation, RX/TX association, and stats retrieval.
- `psp_nl_ops[]` binds command IDs to pre-doit locking helpers, doit/dumpit handlers, policies, and admin-permission flags.
- `psp_nl_mcgrps[]` declares `mgmt` and `use` multicast groups.
- `psp_nl_family` registers the family as `parallel_ops = true`.

Dependencies:
- Depends on handler prototypes from `psp-nl-gen.h` and UAPI constants in `<uapi/linux/psp.h>`.

Integration role:
- Boilerplate layer between netlink messages and hand-written PSP logic elsewhere (`psp_nl_*` functions are declared, not defined here).

Risks:
- Being generated, manual edits would be overwritten.
- Policy constraints are part of the userspace ABI and must stay synchronized with the YAML source.

Study notes:
- Read this to understand exact netlink command shapes and privilege boundaries before reading handler implementations.
