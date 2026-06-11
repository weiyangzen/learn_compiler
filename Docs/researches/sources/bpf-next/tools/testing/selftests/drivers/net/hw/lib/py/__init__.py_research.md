# Research: sources/bpf-next/tools/testing/selftests/drivers/net/hw/lib/py/__init__.py

Source group: `group-004610-d1991a32906b`
Grouped report: `Docs/researches/groups/group-004610-d1991a32906b_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/hw/lib/py/__init__.py`
Purpose: compatibility/export shim for hardware-driver selftests, re-exporting net selftest helpers plus driver-specific environment/loading classes under one `lib.py` import surface. Important configuration is `KSFT_DIR` resolution and the curated `__all__` list combining `net.lib.py` and `drivers.net.lib.py` symbols. Dependencies are Python importability of kernel selftest packages and the sibling driver library; integration role is making per-test imports short and uniform. Risks/study notes: a `ModuleNotFoundError` aborts the test process with exit code `4`, and this file duplicates/export-orders many symbols, so drift versus the real driver library API is a maintenance concern.
