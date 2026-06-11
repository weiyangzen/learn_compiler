# Research: sources/bpf-next/net/rds/rds_single_path.h

Source group: `group-004124-c9965fcd0a1f`
Grouped report: `Docs/researches/groups/group-004124-c9965fcd0a1f_research.md`

## `sources/bpf-next/net/rds/rds_single_path.h`
- Purpose: compatibility macro layer mapping legacy single-path field names onto `c_path[0]`.
- Important symbols: aliases like `c_transport_data`, `c_flags`, `c_send_w`, `c_lock`, `c_next_tx_seq`.
- Dependencies/integration/risks: lets single-path code compile against the newer multipath-aware `struct rds_connection`; risk is readability and hidden coupling, since field-like identifiers are actually macros into path zero.
