# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tdc.py

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tdc.py`
Purpose: main Python driver for tc selftests, responsible for loading JSON cases, resolving plugins, preparing environments, executing commands, verifying outputs, and emitting TAP/XUnit. Important symbols include `PluginMgr`, `replace_keywords`, `exec_cmd`, `prepare_env`, `run_one_test`, multiprocess batching via `mp_bins`/`test_runner_mp`, and config substitution through `NAMES`/`ENVIR`. Integration role: this is the tc-testing control plane; all JSON files are inert without its command templating, plugin callbacks, filtering, and result collation. Risks/study notes: there are visible bugs/inconsistencies in `PluginMgr.__init__` (treats `plugin_instances` as a list while initialized as `[]` but indexed by string), `_make_argparser` references `self` inside a staticmethod, and `find_in_json_dict` references undefined names (`outputJSON`, `matchJSON`, `rest`), so some paths likely depend on behavior elsewhere or are currently broken.
