# Research: sources/bpftool/scripts/mailmap-update.sh

Source group: `group-004684-67b5473be43a`
Grouped report: `Docs/researches/groups/group-004684-67b5473be43a_research.md`

## `sources/bpftool/scripts/mailmap-update.sh`
- Purpose: regenerate bpftool’s `.mailmap` from linux `.mailmap` entries matching current bpftool commit author emails.
- Important symbols/config: positional args `BPFTOOL_REPO` and `LINUX_REPO`, temporary file/trap cleanup, `git log --format='<%ae>' | sort -u`, `grep_lines` helper.
- Dependencies: Bash, `git`, `grep`, `sort`, `mktemp`; assumes current working directory’s git log is the bpftool repo history being queried.
- Integration role: contributor metadata sync, called by `sync-kernel.sh` after importing upstream changes.
- Risks: usage string says `./update-mailmap.sh` while filename is `mailmap-update.sh`. It only matches by author email suffix and overwrites bpftool `.mailmap` entirely; if linux `.mailmap` lacks desired aliases, data is lost.
- Study notes: the script intentionally tolerates missing matches with `grep ... || true`, so empty outputs are possible.
