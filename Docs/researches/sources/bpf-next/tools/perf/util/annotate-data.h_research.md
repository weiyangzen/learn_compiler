# Research: sources/bpf-next/tools/perf/util/annotate-data.h

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate-data.h`
- Purpose/integration: Public interface and data model for typed annotation, exposing state kinds, tracked register/stack state, data-type trees, histograms, debug stats, and APIs used by `annotate.c` and arch backends.
- Important symbols/deps: `enum type_state_kind`, `struct data_loc_info`, `struct annotated_data_type`, `struct type_state{,_reg,_stack}`, `TYPE_STATE_MAX_REGS`, and APIs like `find_data_type()`, `annotated_data_type__update_samples()`, `get_global_var_type()`, `annotated_data_type__get_member_name()`; most DWARF-heavy pieces are conditional on `HAVE_LIBDW_SUPPORT`.
- Risks/study notes: header documents that register tracking must be cross-arch and caps at 32 registers; non-libdw fallback stubs return failure/no-op, so typed annotation silently disappears when built without libdw.
