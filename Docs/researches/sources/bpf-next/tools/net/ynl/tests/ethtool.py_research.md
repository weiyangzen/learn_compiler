# Research: sources/bpf-next/tools/net/ynl/tests/ethtool.py

Source group: `group-004433-8f196c397bfb`
Grouped report: `Docs/researches/groups/group-004433-8f196c397bfb_research.md`

## `sources/bpf-next/tools/net/ynl/tests/ethtool.py`
- Purpose: Python CLI “ethtool wannabe” built on the Python YNL stack for interactive get/set operations.
- Important symbols: `args_to_req()`, `do_set()`, `do_get()`, `bits_to_dict()`, `print_field()`, `print_speed()`, and a large `main()` option dispatcher mapping CLI flags to YNL operation names like `eee-get`, `rings-set`, `tsinfo-get`.
- Dependencies: local Python YNL modules (`cli.schema_dir/spec_dir`, `lib.YnlFamily`), `argparse`, `pprint`, `re`, `os`.
- Integration role: exercises Python-side spec loading and request/reply conversion, and serves as a functional test target for `test_ynl_ethtool.sh`.
- Risks/study notes: input conversion is mostly string pass-through in `args_to_req()`, so type coercion is delegated to YNL internals; several set/show paths are `TODO` or “not implemented”. One visible oddity: `--show-ring` calls `channels-get` instead of a rings op, which may be intentional/test-driven or a likely bug candidate.
