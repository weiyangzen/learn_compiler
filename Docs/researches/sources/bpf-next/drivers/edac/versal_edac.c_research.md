# Research: sources/bpf-next/drivers/edac/versal_edac.c

Source group: `group-001283-0c6df3c9a6c0`
Grouped report: `Docs/researches/groups/group-001283-0c6df3c9a6c0_research.md`

## `sources/bpf-next/drivers/edac/versal_edac.c`
- Purpose: Xilinx/AMD Versal DDRMC EDAC platform driver. It consumes DDRMC ECC status plus NOC address-decoder state to report CE/UE events and supports debugfs-based poison injection.
- Important symbols/config: main flow is `mc_probe()` -> `mc_init()` -> `xlnx_register_event()` -> `enable_intr()`. Error extraction is `get_error_info()` plus `get_ce_error_info()`/`get_ue_error_info()`, and physical address reconstruction is `convert_to_physical()`. `PCSR_UNLOCK_VAL`/`PCSR_LOCK_VAL` are required for status/interrupt writes.
- Dependencies/integration: integrates with Versal firmware event manager (`xlnx_register_event`), platform MMIO resources `"base"` and `"noc"`, EDAC core, and optional debugfs injection logic that programs ECC flip registers and NOC ADEC match registers.
- Risks: correctness depends on decoded row/col/bank/group/rank/channel bit maps from NOC ADEC registers; several register-offset definitions for ECCR1 CE/UE fields are close and deserve scrutiny when validating against hardware docs. Callback flow is firmware-driven rather than a local IRQ handler.
- Study notes: compare its address-map setup with `synopsys_edac.c`; both build physical addresses from controller-specific decoder registers, but Versal also has firmware-mediated event delivery.
