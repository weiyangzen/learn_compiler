# Research: sources/bpf-next/tools/testing/selftests/ublk/kublk.h

Source group: `group-004673-bb9166e90079`
Grouped report: `Docs/researches/groups/group-004673-bb9166e90079_research.md`

## `sources/bpf-next/tools/testing/selftests/ublk/kublk.h`
Purpose: internal ABI and utility header for the ublk selftest server, defining core structs, flags, helpers, and target interfaces. Important symbols: `dev_ctx`, `ublk_io`, `ublk_tgt_ops`, `ublk_queue`, `ublk_thread`, `ublk_dev`, data-path flags like `UBLKS_IO_*`, batch helpers, integrity helpers, and `build_user_data()`/decode helpers that encode tag/op/qid/target bits into CQE userdata. Dependencies/integration: includes `linux/ublk_cmd.h`, liburing, and shared utilities; every ublk C file depends on it. Risks/study notes: many invariants are encoded only via inline helpers/asserts, so changes to queue counts, op-number widths, or userdata layout are high-risk.
