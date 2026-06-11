# Research: sources/bpf-next/scripts/gdb/linux/genpd.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/genpd.py`
Prints a summary of generic power domains and their member devices. Important helpers are `kobject_get_path()`, `rtpm_status_str()`, and `LxGenPDSummary.summary_one()`, which walks `gpd_list`, `parent_links`, and `dev_list`. Dependencies are GDB list traversal and the PM-domain structures. Study note: this is a good example of converting linked kernel topology into readable hierarchy without invoking kernel code.
