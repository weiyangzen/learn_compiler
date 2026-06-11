# Research: sources/bcc/tests/python/test_uprobes2.py

Source group: `group-000078-d5670832f24c`
Grouped report: `Docs/researches/groups/group-000078-d5670832f24c_research.md`

## `sources/bcc/tests/python/test_uprobes2.py`
- Purpose: minimal regression test for attaching a uprobe to a freshly built shared object with a fixed text segment.
- Important symbols/configuration: compiles a shared library exporting `fun`; BPF text contains `trace_fun_call`; `attach_uprobe(name=self.ftemp.name.encode(), sym=b"fun", ...)`.
- Dependencies: `gcc`, `subprocess.Popen`, `tempfile`, `bcc.BPF`.
- Integration role: isolates attach-time symbol handling without runtime event validation.
- Risks: no cleanup of the temp file in the shown code; only attachment success is tested.
- Study notes: likely guards against prior relocation/base-address issues in uprobes.
