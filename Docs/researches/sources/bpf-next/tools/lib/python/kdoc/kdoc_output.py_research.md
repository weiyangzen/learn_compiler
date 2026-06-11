# Research: sources/bpf-next/tools/lib/python/kdoc/kdoc_output.py

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/python/kdoc/kdoc_output.py`
Output backend framework for kernel-doc, with `OutputFormat` base filtering logic plus concrete `RestFormat` and `ManFormat` renderers that transform parsed symbols into ReST or troff/manpage text. Important dependencies are `KernelDoc` conventions, many regex-based inline highlight transforms, symbol filtering modes, and formatter-specific table/code-block handling; major risks are output correctness in edge-case markup, coupling to parser field names, and extensive regex rewriting that can mis-handle unusual C/type references.
