# Research: sources/bpf-next/tools/perf/util/record.h

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/record.h`
- Purpose: defines `struct record_opts` and small helpers for recording configuration.
- Important symbols: very broad option struct covering inheritance, sample fields, AUX tracing, clocks, buffering, compression, thread synthesis, control FDs, and off-CPU thresholding; helper `record_opts__no_switch_events()`.
- Dependencies/config: shared with command and util layers; includes perf target description.
- Integration role: common configuration payload handed into `evlist__config()` and related record setup paths.
- Risks: many boolean/set-pair fields encode tri-state semantics (`*_set` plus actual value); callers must preserve those conventions.
- Study notes: `sample_id` and `sample_identifier` are distinct knobs; `user_freq`/`user_interval` use sentinel max values to mean “unset”.
