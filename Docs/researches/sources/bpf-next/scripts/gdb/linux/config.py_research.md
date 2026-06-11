# Research: sources/bpf-next/scripts/gdb/linux/config.py

Source group: `group-004186-df6fb62fa1b0`
Grouped report: `Docs/researches/groups/group-004186-df6fb62fa1b0_research.md`

## `sources/bpf-next/scripts/gdb/linux/config.py`
Adds `lx-configdump`, which reads the embedded compressed kernel config from `kernel_config_data`/`kernel_config_data_end`, decompresses it, and writes it to a file. Dependencies are GDB symbol lookup, `utils.read_memoryview()`, and Python `zlib`. Integration role is user-facing extraction of build config from a live target or crash dump. Risk points are missing `CONFIG_IKCONFIG`, decompression parameter sensitivity, and whole-buffer reads into Python memory.
