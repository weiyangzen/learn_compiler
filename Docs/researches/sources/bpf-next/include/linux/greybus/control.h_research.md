# Research: sources/bpf-next/include/linux/greybus/control.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/greybus/control.h`
- Purpose: Greybus control-protocol device abstraction and control operations.
- Important symbols/config: `struct gb_control` stores device/interface/connection, protocol version, feature booleans for bundle activate/version support, and vendor/product strings. APIs cover object lifecycle plus control-protocol commands for bundle versioning, manifest fetch, connect/disconnect notifications, suspend/resume/deactivate/activate, and mode switch.
- Dependencies/integration: control objects are interface-scoped and depend on the connection layer for protocol traffic.
- Risks: many operations are protocol/firmware capability dependent (`has_bundle_activate`, `has_bundle_version`); header exposes lots of sequencing-sensitive entry points but not their ordering rules.
- Study notes: this is the command surface that bridges manifest discovery and runtime bundle power-management.
