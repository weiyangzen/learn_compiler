# Research: sources/bpf-next/drivers/net/can/c_can/c_can.h

Source group: `group-002354-129974be30df`
Grouped report: `Docs/researches/groups/group-002354-129974be30df_research.md`

## `sources/bpf-next/drivers/net/can/c_can/c_can.h`
- Purpose: shared register map, hardware abstractions, and private driver structures for C_CAN/D_CAN implementations.
- Important symbols: register enums and two register maps (`reg_map_c_can`, `reg_map_d_can`), `struct c_can_driver_data`, `struct c_can_raminit`, `struct c_can_tx_ring`, `struct c_can_priv`, exported lifecycle helpers (`alloc_c_can_dev()`, `register_c_can_dev()`, etc.), and inline TX ring helpers.
- Dependencies: Linux CAN core types, `regmap` for optional syscon RAMINIT, and bus wrappers that fill in function pointers for register access.
- Integration role: common contract between the shared core (`c_can_main.c`) and the platform/PCI frontends. The core relies heavily on the function pointers and geometry fields defined here.
- Risks: TX free-space semantics differ between `BOSCH_D_CAN` and `BOSCH_C_CAN`; the inline helper documents that D_CAN behaves more like a FIFO while C_CAN transmission is priority-ordered by object number.
- Study notes: this header is the architectural map of the driver family. Understanding `struct c_can_priv` is prerequisite to reading the rest.
