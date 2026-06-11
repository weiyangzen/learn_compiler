# Research: sources/bpf-next/drivers/vfio/pci/pds/dirty.h

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/pds/dirty.h`
Purpose: declares dirty-tracking data structures and VFIO log entry points for the PDS driver. Important symbols: `pds_vfio_region`, `pds_vfio_dirty`, enable/disable helpers, and `pds_vfio_dma_logging_*` prototypes. Integration role: shared state contract between dirty logging code and the main VFIO device struct. Study note: field layout shows the design choice to mirror host seq and ack bitmaps per tracked region.
