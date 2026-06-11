# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_0_default.h

Source group: `group-001528-545f8b204993`
Grouped report: `Docs/researches/groups/group-001528-545f8b204993_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_0_default.h`
Purpose: register reset/default-value table for the SDMA0 4.0 hardware block. Every `mmSDMA0_*_DEFAULT` macro encodes the power-on or expected baseline value for one MMIO register.

Important symbols/configuration: the file covers global control (`POWER_CNTL`, `CLK_CTRL`, `CNTL`, `CHICKEN_BITS`), address/VM state (`VM_*`, `UTCL1_*`, `GB_ADDR_CONFIG*`), debug/error/perf registers, and four execution contexts: `GFX_*`, `PAGE_*`, `RLC0_*`, `RLC1_*`. Default values expose notable policy: `CNTL_DEFAULT=0x2` leaves `UTC_L1` enabled bit-style defaults, `POWER_CNTL_DEFAULT=0x0003c000`, `VERSION_DEFAULT=0x00000400`, and many queue/ring bases and pointers default to zero.

Dependencies: pairs naturally with the 4.0 offset header for register addresses and the 4.0 shift/mask header for field encoding/decoding. By itself it is data only.

Integration role: likely consumed by low-level AMD DRM/AMDGPU init, reset, golden-register, or validation code that compares live MMIO contents against expected ASIC defaults before enabling rings and VM translation.

Risks: this is highly brittle hardware metadata. A wrong constant can silently misprogram power, VM, queue, or preemption behavior. The repetition across `GFX`, `PAGE`, `RLC0`, and `RLC1` increases copy/paste risk, and reserved-looking defaults such as `CONTEXT_REG_TYPE*` / `PUB_REG_TYPE*` should not be changed casually.

Study notes: the file is almost certainly generated from ASIC register descriptions. Read it as “what value should exist,” not “how to interpret that value”; interpretation lives in the mask header.
