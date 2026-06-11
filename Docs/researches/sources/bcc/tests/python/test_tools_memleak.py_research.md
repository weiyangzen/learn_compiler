# Research: sources/bcc/tests/python/test_tools_memleak.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_tools_memleak.py`
- Purpose: integration test for the `tools/memleak.py` CLI against a purpose-built leaking process.
- Important symbols/configuration: `setUpModule()` compiles `test_tools_memleak_leaker_app.c`; `cfg.cmd_format` wraps `memleak.py` with `stdbuf` and `timeout`; `run_leaker()` waits for the first snapshot before triggering the leak.
- Dependencies: `gcc`, `subprocess`, `tempfile`, `platform`, `utils.kernel_version_ge`, the `memleak.py` tool.
- Integration role: tests the shipped CLI tool end to end, including attachment timing and leak-size reporting for several allocator APIs.
- Risks: relies on output text containing `"with outstanding allocations"` and later lines with `"byte"`; fragile to CLI output changes. Process cleanup is minimal.
- Study notes: the handshake over child stdin is deliberate so probes are attached before the allocation happens.
