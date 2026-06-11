# Research: sources/bpf-next/arch/s390/include/asm/qdio.h

Source group: `group-000865-d3b8050d756b`
Grouped report: `Docs/researches/groups/group-000865-d3b8050d756b_research.md`

## `sources/bpf-next/arch/s390/include/asm/qdio.h`
Large packed ABI header for QDIO queues and buffers. It defines queue counts/sizes, `qdr`, `qib`, `slib`, `slsb`, `qaob`, SBAL element formats/flags, queue capability flags, `qdio_ssqd_desc`, callback type `qdio_handler_t`, error codes, initialization struct, and the full procedural API for allocate/establish/activate/inspect/add/shutdown/free. Integration is with CCW devices, DMA64 channel I/O, thin interrupts, and storage list buffer management; risk is high because almost every struct is packed/aligned to hardware expectations and buffer-state flags encode protocol semantics.
