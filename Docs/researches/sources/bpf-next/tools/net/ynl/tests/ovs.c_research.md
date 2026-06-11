# Research: sources/bpf-next/tools/net/ynl/tests/ovs.c

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/ovs.c`
- Purpose: CRUD-style test for the OVS datapath family using generated requests/replies.
- Important symbols: create/get/dump/delete flow via `ovs_datapath_new_req_alloc()`, `ovs_datapath_get_req_alloc()`, generated setters, and teardown cleanup keyed by `dp_name`.
- Dependencies: `ynl.h`, kselftest harness, generated `ovs_datapath-user.h`.
- Integration role: simple end-to-end coverage of create/doit + dump + teardown for a family using fixed header and named datapath attributes.
- Risks/study notes: teardown stores a string literal in `self->dp_name`; safe here because it is never freed, only reused as request input. Assertions focus on object discovery rather than deep field validation.
