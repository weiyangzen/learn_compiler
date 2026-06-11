# Research: sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-4-1.c

Source group: `group-002194-9cdf68ff8e96`
Grouped report: `Docs/researches/groups/group-002194-9cdf68ff8e96_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/camss/camss-csid-4-1.c`
Purpose: CSID hardware-ops implementation for early gen1 revision 4.1.

Important symbols/configuration: `csid_configure_stream()` either configures the built-in test generator or external PHY input, then populates CID LUT and CID config for VC0/CID0; testgen programming uses blanking, line count, bytes/line, DT, and payload mode registers; `csid_reset()` writes `0x7fff` to reset command and waits for completion; `csid_subdev_init()` enables gen1 test pattern menu support.

Dependencies/integration: Uses shared `csid_device`, `csid_testgen_modes`, and format lookup helpers. Assumes a single VC/CID stream model.

Risks: Hard-coded `vc = 0` and `cid = vc * 4` mean no visible multi-VC demux support in this revision-specific file. Stream disable mainly shuts off testgen and does not obviously undo CID programming.

Study notes: Compare with 4.7 to see how later gen1 revisions add packed 10-bit output handling while retaining the same overall programming model.
