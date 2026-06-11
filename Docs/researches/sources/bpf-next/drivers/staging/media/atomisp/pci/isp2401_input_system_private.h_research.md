# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/isp2401_input_system_private.h

Source group: `group-003327-6275293009e2`
Grouped report: `Docs/researches/groups/group-003327-6275293009e2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/isp2401_input_system_private.h`
Private 2401 ibuf-controller access and dump helpers. It provides inline MMIO load/store, per-process state extraction (`ibuf_ctrl_get_proc_state`), aggregate state collection, and verbose formatted dumping of every register-derived field. Integration role is debug/inspection support around the ibuf controller. Risk: many repeated MMIO loads with no synchronization snapshot, so dumped state may be internally inconsistent on live hardware.
