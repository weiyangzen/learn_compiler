# Research: sources/bpf-next/tools/testing/selftests/net/lib/py/consts.py

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/py/consts.py`
Path/bootstrap constants for Python selftests: computes `KSFT_DIR`, top-of-tree `KSRC`, and `KSFT_MAIN_NAME` from the current file and `sys.argv[0]`. It depends on `pathlib` and the on-disk source/install layout; integration is mostly via modules like `ksft.py` and `ynl.py` that need repo-relative resolution or test naming. Risks are confined to path assumptions if the installed selftests layout changes. Study note: `KSFT_MAIN_NAME` drives KTAP case names.
