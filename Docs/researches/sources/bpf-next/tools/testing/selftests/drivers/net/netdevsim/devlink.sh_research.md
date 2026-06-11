# Research: sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/devlink.sh

Source group: `group-004613-a76ee3ec7a86`
Grouped report: `Docs/researches/groups/group-004613-a76ee3ec7a86_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/netdevsim/devlink.sh`
- Purpose: broad devlink/netdevsim conformance test covering flash, params/defaults, regions, reload, netns migration, resources, info, health reporters, and function rate APIs.
- Important symbols/config: creates `netdevsim10` with 4 ports, uses debugfs under `/sys/kernel/debug/netdevsim/$DEV_NAME/` to inject behavior and validate internal state; `DL_HANDLE=netdevsim/netdevsim10`.
- Integration role: cross-checks devlink userspace operations against debugfs-backed simulated device state, often before and after `devlink dev reload`.
- Dependencies: `lib.sh`, `devlink`, `jq`, debugfs, netns support, netdevsim SR-IOV/rate features.
- Risks: very broad and stateful; many tests depend on specific devlink JSON schemas and debugfs filenames; failures can come from tool syntax support (`param default`, `resource scope`) rather than kernel logic.
- Study notes: this file is effectively a capability map for netdevsim’s devlink emulation, especially how debugfs knobs drive negative-path testing.
