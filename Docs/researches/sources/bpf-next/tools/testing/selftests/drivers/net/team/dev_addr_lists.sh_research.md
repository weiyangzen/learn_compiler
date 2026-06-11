# Research: sources/bpf-next/tools/testing/selftests/drivers/net/team/dev_addr_lists.sh

Source group: `group-004614-881460e11e43`
Grouped report: `Docs/researches/groups/group-004614-881460e11e43_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/team/dev_addr_lists.sh`
Purpose: lightweight regression wrapper for team cleanup of address lists (`dev->uc`, `dev->mc`) using shared LAG cleanup logic. Important symbols: `team_cleanup()` delegates to `test_LAG_cleanup "team" "lacp"`; `destroy()` removes leftover dummy/team/macvlan devices; `cleanup()` hooks `pre_cleanup`. Dependencies: forwarding library and `../bonding/lag_lib.sh`. Integration role: team-specific entry point reusing bonding/LAG validation infrastructure. Risks/study notes: almost all semantics are external in `lag_lib.sh`, so this file is mainly plumbing.
