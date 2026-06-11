# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dvo.c

Source group: `group-001660-9006aae18530`
Grouped report: `Docs/researches/groups/group-001660-9006aae18530_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dvo.c`
Implements legacy DVO output discovery and encoder/connector plumbing around external DVO chips. Key pieces are the static device table (`sil164`, `ch7xxx`, `ivch`, `tfp410`, `ch7017`, `ns2501`), per-chip `intel_dvo_dev_ops`, DVO register programming in pre-enable/enable/disable, and connector mode/detect flows using GMBUS/bit-banging and optional panel fixed modes. Integration role is old display-output support; risks include fragile device probing, temporary DPLL 2x clock forcing for `ns2501`, and dependence on external chip ops for actual correctness.
