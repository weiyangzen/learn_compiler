# Research: sources/bpf-next/tools/testing/selftests/net/lib/py/__init__.py

Source group: `group-004647-ad24ca4d81b8`
Grouped report: `Docs/researches/groups/group-004647-ad24ca4d81b8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/lib/py/__init__.py`
Aggregator module for Python net selftest helpers: re-exports constants, assertion/test-runner helpers, namespace wrappers, command helpers, BPF utilities, netdevsim wrappers, and YNL family wrappers under one import surface. Dependencies are the sibling Python modules plus whatever those modules pull in (`ip`, `bpftool`, `ynl`, etc.); integration role is convenience and API stabilization for Python tests like `link_netns.py`. Risk is mostly namespace sprawl and tight coupling to re-export names. Study note: `__all__` defines the intended public helper surface for test authors.
