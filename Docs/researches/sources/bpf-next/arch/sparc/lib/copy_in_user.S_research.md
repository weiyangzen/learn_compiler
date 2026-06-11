# Research: sources/bpf-next/arch/sparc/lib/copy_in_user.S

Source group: `group-000894-3a127dde5018`
Grouped report: `Docs/researches/groups/group-000894-3a127dde5018_research.md`

## `sources/bpf-next/arch/sparc/lib/copy_in_user.S`
Implements `raw_copy_in_user`, copying from user pointer to user pointer with exception-table guarded AIUS loads/stores. The algorithm is intentionally simple: fast 8-byte/4-byte paths for small aligned copies and a byte fallback, with helper return stubs that compute remaining bytes. Integration note from the comment: this is used mostly for small compat-layer and register-window moves; risk is limited optimization and reliance on `%asi` already being set appropriately.
