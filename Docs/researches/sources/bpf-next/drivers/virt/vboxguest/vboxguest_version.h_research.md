# Research: sources/bpf-next/drivers/virt/vboxguest/vboxguest_version.h

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virt/vboxguest/vboxguest_version.h`
- Purpose: embeds the guest additions version reported to the host.
- Important symbols: `VBG_VERSION_MAJOR/MINOR/BUILD`, `VBG_SVN_REV`, `VBG_VERSION_STRING`.
- Dependencies: consumed by `vbg_report_guest_info()` in `vboxguest_core.c`.
- Integration role: host-visible compatibility/version metadata, not just local build decoration.
- Risks: comments explicitly say this must stay synced with upstream VirtualBox versioning when features are ported; stale values could misrepresent guest capability level.
- Study notes: current visible values are `6.0.0`, build `0`, revision `127566`.
