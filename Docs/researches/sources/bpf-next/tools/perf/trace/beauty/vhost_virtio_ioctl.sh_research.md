# Research: sources/bpf-next/tools/perf/trace/beauty/vhost_virtio_ioctl.sh

Source group: `group-004543-a5a591892617`
Grouped report: `Docs/researches/groups/group-004543-a5a591892617_research.md`

## `sources/bpf-next/tools/perf/trace/beauty/vhost_virtio_ioctl.sh`
Generates two vhost ioctl arrays from `vhost.h`: one for write/none commands and one for read-returning commands, allowing runtime selection based on `_IOC_READ`. The split matters because some vhost command numbers are reused with differing directions.
