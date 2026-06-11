# Research: sources/babeltrace/tests/cli/test_output_path_ctf_non_lttng_trace.py

Source group: `group-000040-0657090a7d1f`
Grouped report: `Docs/researches/groups/group-000040-0657090a7d1f_research.md`

## `sources/babeltrace/tests/cli/test_output_path_ctf_non_lttng_trace.py`
- Purpose: verifies that `sink.ctf.fs` preserves relative directory structure when copying generic CTF traces from nested input directories.
- Key symbols/config: fixture `output_dir` builds nested input trees with `shutil.copytree`, runs CLI with `-c sink.ctf.fs` and `path=...`, then tests for `metadata` files at mirrored relative paths.
- Dependencies/integration/risks: depends on `pathlib`, `shutil`, pytest, and CLI utils. It checks filesystem layout only, not event content; useful for path-mapping semantics of non-LTTng inputs.
