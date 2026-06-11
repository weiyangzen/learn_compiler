# Research: sources/bpf-next/sound/soc/sof/amd/acp-probes.c

Source group: `group-004387-aae7c4141c5b`
Grouped report: `Docs/researches/groups/group-004387-aae7c4141c5b_research.md`

## `sources/bpf-next/sound/soc/sof/amd/acp-probes.c`
- Purpose: AMD implementation of SOF probe client host ops using compressed-stream plumbing.
- Important symbols: `acp_probes_ops`, `acp_probes_register()`, `acp_probes_unregister()`, and compr callbacks for startup/shutdown/set_params/trigger/pointer.
- Dependencies: SOF client framework, compress runtime, shared ACP stream allocator/configurator.
- Integration role: creates `"acp-probes"` client device, reserves an ACP stream for probe capture, writes probe buffer size to scratch, and reports accumulated compressed position.
- Risks/study notes: trigger callback is intentionally no-op; shutdown assumes `runtime->private_data` still points to a valid ACP stream.
