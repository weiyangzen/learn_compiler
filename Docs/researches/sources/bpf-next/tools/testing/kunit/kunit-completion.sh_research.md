# Research: sources/bpf-next/tools/testing/kunit/kunit-completion.sh

Source group: `group-004570-fe1b5b765bf7`
Grouped report: `Docs/researches/groups/group-004570-fe1b5b765bf7_research.md`

## `sources/bpf-next/tools/testing/kunit/kunit-completion.sh`
- Purpose: bash completion wrapper for `kunit.py`.
- Important symbols: `_kunit_dir`, `_kunit()` function, calls to `${script} --list-cmds` and `${script} <subcmd> --list-opts`, and `complete -o default -F _kunit` registrations for `kunit.py`, `kunit`, and the relative path form.
- Dependencies/integration: requires bash-completion’s `_init_completion` helper and a working `kunit.py` that implements hidden `--list-cmds`/`--list-opts`.
- Risks: completion shells out on every completion request, so latency/failure behavior depends on Python startup and script correctness.
- Study notes: tight coupling to `kunit.py`’s hidden CLI inspection mode keeps option completion self-updating without duplicating parser state.
