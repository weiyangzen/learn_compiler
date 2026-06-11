# Research: sources/bpf-next/include/linux/fsl/bestcomm/bestcomm_priv.h

Source group: `group-003758-9554b61eab0a`
Grouped report: `Docs/researches/groups/group-003758-9554b61eab0a_research.md`

## `sources/bpf-next/include/linux/fsl/bestcomm/bestcomm_priv.h`
Purpose: private BestComm engine/task-image definitions and low-level register helpers.
Key symbols/config: engine geometry constants, `struct bcom_tdt`, `struct bcom_engine`, task image header, descriptor opcode/pragma fields, initiator IDs/priorities, task allocation/image loading APIs, and inline MMIO helpers manipulating `bcom_eng`.
Dependencies/integration: intended for the core BestComm engine and intermediate layers, not client drivers; depends on OF, MPC52xx SDMA registers, SRAM support.
Risks/study notes: many helpers dereference global `bcom_eng`, so initialization ordering is critical. Pragma/initiator fields are hardware-specific bit encodings; mistakes here alter DMA execution semantics directly.
