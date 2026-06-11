# Research: sources/bpf-next/include/media/tuner-types.h

Source group: `group-003827-f3ba2419a048`
Grouped report: `Docs/researches/groups/group-003827-f3ba2419a048_research.md`

## `sources/bpf-next/include/media/tuner-types.h`
Purpose: data-driven description of analog/digital tuner capabilities. It defines parameter/tuner structs (`tuner_range`, `tuner_params`, `tunertype`), many detailed per-tuner electrical/tda9887 behavior flags, and exported `tuners[]` metadata.  
Dependencies/integration: used by legacy/simple tuner drivers to convert frequency requests into control bytes and IF behavior. Risk/study note: numerous bitfields encode analog-domain quirks; comments are part of the spec and necessary to interpret otherwise opaque flags.
