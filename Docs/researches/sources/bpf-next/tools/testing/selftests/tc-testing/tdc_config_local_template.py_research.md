# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tdc_config_local_template.py

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tdc_config_local_template.py`
Purpose: template for local overrides to avoid editing checked-in config. Important configuration points are `ENVIR = os.environ.copy()`, optional extra templated binaries in `EXTRA_NAMES`, and injected environment variables for tools like Valgrind. Integration role: extension hook for site-specific setup used indirectly by `tdc_config.py`. Risks/study notes: it is documentation-as-code rather than active logic; consumers must copy/rename it to `tdc_config_local.py` to take effect.
