# Research: sources/bcc/libbpf-tools/trace_helpers.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/trace_helpers.h`
Public interface for the helper library. It defines symbol/partition cache types, histogram printers, kernel feature probes, conversion helpers, and timestamp/loadavg helpers. Integration role is broad: many tools in this directory depend on this header instead of reimplementing attach probing and formatting utilities.
