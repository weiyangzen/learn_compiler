# Research Closeout Audit

Generated: 2026-06-12
Last verified: 2026-06-12T12:10:43+08:00

## Git Sync

- Remote: `origin git@github.com:weiyangzen/learn_compiler.git`
- Branch: `main`
- `git fetch --all --prune`: completed
- `git merge --ff-only origin/main`: fast-forwarded to `545c4024016c2c7c2f1ac5c16325246a0bd9baf1`
- Merge conflicts: none
- Local pre-merge research artifacts were preserved under `.tmp_remote_merge_backup_20260612T115915/`.

## Subset A Evidence

Subset A research artifacts are now tracked on `origin/main` under `Docs/researches/`.

- Checklist work items: `12801`
- Checklist accepted: `12801`
- Checklist pending: `0`
- Checklist worker-produced pending master: `0`
- Produced progress: `12801/12801 (100.00%)`
- Acceptance progress: `12801/12801 (100.00%)`
- Manifest source files covered by final file index: `157279`
- `Docs/researches/file_research_index.tsv`: `157279` data rows, all `OK`
- `Docs/researches/folder_research_index.tsv`: `12297` data rows, all `OK`
- Missing or tiny final per-file reports from the subset A index: `0`
- Missing or tiny folder reports from the subset A index: `0`
- Source roots present in the subset A index: `19/19`

## Subset B Evidence

Subset B local master/worker artifacts were preserved before the fast-forward
merge, then merged into the current `Docs/researches/` tree without overwriting
subset A artifacts.

- Checklist work items: `11064`
- Checklist accepted: `11064`
- Checklist pending: `0`
- Checklist worker-produced pending master: `0`
- Produced progress: `11064/11064 (100.00%)`
- Acceptance progress: `11064/11064 (100.00%)`
- Manifest source files covered by final file index: `313461`
- `Docs/researches/combined_file_research_index.tsv`: includes `313461` subset B data rows, all `OK`
- `Docs/researches/combined_folder_research_index.tsv`: includes `28793` subset B data rows, all `OK`
- Missing or tiny final per-file reports from the subset B index: `0`
- Missing or tiny folder reports from the subset B index: `0`

## Combined Closeout

- Combined file-level source paths: `470740`
- Combined file index: `Docs/researches/combined_file_research_index.tsv`
- Combined folder index: `Docs/researches/combined_folder_research_index.tsv`
- A/B file-level source path overlap: `0`
- Combined accepted work items: `23865/23865 (100.00%)`
- Combined produced work items: `23865/23865 (100.00%)`
- Full closeout from subset A + subset B: proven by current local evidence.

## Runtime State

- Research cron entries: none for `learn_compiler`
- Research tmux sessions: none for `lc_a_` or `lc_b_`
- Research worker processes: none for `subset_a_research.py`, `subset_b_research.py`, or `codex exec`
