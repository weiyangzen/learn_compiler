# Research: sources/bpf-next/security/landlock/audit.c

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/audit.c`
Purpose: emits Landlock-specific audit records and contains KUnit tests for layer/hierarchy selection helpers. Important symbols: `fs_access_strings`/`net_access_strings`, `get_blocker()`, `log_blockers()`, `log_domain()`, `get_hierarchy()`, `get_denied_layer()`, `get_layer_from_deny_masks()`, `is_valid_request()`, `landlock_log_denial()`, and `landlock_log_drop_domain()`. Dependencies: kernel audit APIs, `cred.h`, `domain.h`, `ruleset.h`, and `access.h`; consumes `struct landlock_request` from `audit.h`. Integration role: turns internal denial state into stable audit output, including domain allocation/deallocation lifecycle records and per-layer blame selection. Risks/study notes: correctness depends on callers populating `landlock_request` consistently; optional access denials use compressed `deny_masks`, so adding new optional bits or request types needs matching blocker strings, validation, and decoder logic.
