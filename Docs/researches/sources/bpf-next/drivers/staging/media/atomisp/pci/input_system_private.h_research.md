# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_private.h

Source group: `group-003325-ea151e805950`
Grouped report: `Docs/researches/groups/group-003325-ea151e805950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/input_system_private.h`
Thin aggregation header for per-generation private input-system internals. It simply includes `isp2401_input_system_private.h` and `isp2400_input_system_private.h`. Its role is build-time multiplexing, not logic. Study note: actual behavior is hidden in unavailable generation-specific headers.
