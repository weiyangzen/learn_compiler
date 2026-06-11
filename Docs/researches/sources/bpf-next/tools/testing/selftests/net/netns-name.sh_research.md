# Research: sources/bpf-next/tools/testing/selftests/net/netns-name.sh

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netns-name.sh`
- Purpose: validates device moves across namespaces with respect to name conflicts, rename-on-move, alternative names, and same-ifindex creation in different netns.
- Important symbols/configuration: constants `DEV`, `DEV2`, `ALT_NAME`, `NSIM_ADDR`; uses `create_netdevsim()` for notifier-sensitive move coverage; `fail()` records errors without immediate exit.
- Dependencies: `lib.sh` helpers `setup_ns`, `cleanup_netdevsim`, `create_netdevsim`; `ip link` support for `altname` and explicit `index`.
- Integration role: targeted namespace/device-naming regression suite, especially around kernel notifier paths when moving devices.
- Risks: assumes netdevsim availability; mixes immediate-fail and accumulated-fail styles; cleanup relies on variables provided by `setup_ns`.
- Study notes: the alt-name tests are the most kernel-API-specific part: duplicate alt-names across namespaces are allowed until a move would create a collision.
