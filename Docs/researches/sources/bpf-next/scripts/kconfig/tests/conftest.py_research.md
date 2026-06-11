# Research: sources/bpf-next/scripts/kconfig/tests/conftest.py

Source group: `group-004189-e1db5736bcba`
Grouped report: `Docs/researches/groups/group-004189-e1db5736bcba_research.md`

## `sources/bpf-next/scripts/kconfig/tests/conftest.py`
Purpose: shared pytest harness for driving `scripts/kconfig/conf` in isolated temp directories and checking stdout/stderr/config outputs. Key symbols/classes: `CONF_PATH`, `Conf`, `_run_conf()`, mode helpers (`oldconfig`, `allyesconfig`, `randconfig`, etc.), comparison helpers, `conf` fixture. Dependencies: Python stdlib (`subprocess`, `tempfile`, `shutil`) and the built `scripts/kconfig/conf` binary. Integration role: common execution substrate for the entire Kconfig test suite, normalizing `srctree`, clearing `KCONFIG_DEFCONFIG_LIST`, and capturing outputs. Risks/study notes: interactive modes are simulated by repeatedly writing newline; this is robust enough for these tests but can hide timing/input-corner issues.
