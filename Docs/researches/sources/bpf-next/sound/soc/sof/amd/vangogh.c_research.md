# Research: sources/bpf-next/sound/soc/sof/amd/vangogh.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/vangogh.c`
- Purpose: Vangogh-specific DAI table plus quirk-driven ops overrides.
- Important symbols: `vangogh_sof_dai[]`, `sof_vangogh_post_fw_run_delay()`, `sof_vangogh_ops_init()`.
- Dependencies: DMI quirk table from `acp.c`, shared AMD common ops, optional signed-firmware loader.
- Integration role: clones common ops, installs Vangogh DAIs, and conditionally swaps in `acp_sof_load_signed_firmware` and a post-firmware-run delay hook.
- Risks/study notes: post-boot delay only applies after first boot; comments describe suspend/resume instability mitigation rather than a generic requirement.
