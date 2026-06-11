# Research: sources/bpftool/scripts/sync-kernel.sh

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/scripts/sync-kernel.sh`
- Purpose: heavyweight synchronization script to import bpftool-related changes from the upstream kernel tree into this mirror repository.
- Important symbols/config: environment overrides for baselines/tips (`BPF_NEXT_BASELINE`, `BPF_BASELINE`, `BPF_NEXT_TIP_COMMIT`, `BPF_TIP_COMMIT`, `SKIP_LIBBPF_UPDATE`, `MANUAL_MODE`); `PATH_MAP` controlling which kernel paths are mirrored and where; `BPFTOOL_TREE_FILTER` for `git filter-branch` path relocation.
- Dependencies: Bash, `git`, `awk`, `sed`, `patch`, `diff`, `wc`, `grep`, writable clones of bpftool and kernel repos, libbpf submodule access.
- Integration role: repository maintenance backbone. It updates libbpf, cherry-picks bpftool-related commits from `bpf-next` and `bpf`, rewrites a filtered kernel view, reapplies patches to the mirror, updates `.mailmap`, and verifies repository consistency.
- Risks: high operational complexity and many destructive-ish git operations (`checkout -b`, `branch -D`, `filter-branch`, `git am`, cherry-pick conflict handling). It relies on commit “signatures” derived from subject/body/shortstat, which can produce false matches or misses. Manual conflict resolution paths are integral.
- Study notes: `PATH_MAP` is the most important static artifact here because it documents exactly which kernel files subset A mirrors. Verification uses an expected-diff patch to normalize known repo divergences before diffing.
