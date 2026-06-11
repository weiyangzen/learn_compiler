# Research: sources/bcc/examples/tracing/bitehist.py

Source group: `group-000063-6a066a8080c9`
Grouped report: `Docs/researches/groups/group-000063-6a066a8080c9_research.md`

## `sources/bcc/examples/tracing/bitehist.py`
- Purpose: prints both log2 and linear histograms of completed block I/O sizes.
- Key symbols/config: two `BPF_HISTOGRAM` maps, `trace_req_done()` increments on `req->__data_len / 1024`, and Python picks one of several kernel completion probes depending on kernel version.
- Integration/risk/study notes: good example of runtime probe fallback for kernel compatibility.
