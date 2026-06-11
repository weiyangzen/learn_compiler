# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/tonga_ih.c

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/tonga_ih.c`
- Purpose: interrupt-handler ring implementation for Tonga/VI (`IH` IP block version 3.0).
- Important symbols/configuration: `tonga_ih_irq_init`, `tonga_ih_enable_interrupts`, `tonga_ih_disable_interrupts`, `tonga_ih_get_wptr`, `tonga_ih_decode_iv`, `tonga_ih_set_rptr`, soft-reset helpers, `tonga_ih_ip_funcs`, and `tonga_ih_funcs`.
- Dependencies: uses `amdgpu_irq_*` and `amdgpu_ih_ring_*` infrastructure plus VI-era OSS/BIF register headers. Relies on doorbell support and writeback memory in `adev->irq.ih`.
- Integration role: owns IH ring allocation, MMIO programming, overflow recovery, vector decoding, suspend/resume handling, and SRBM soft-reset detection for this GPU family.
- Risks: overflow handling intentionally skips ahead to `(wptr + 16)`, which is a recovery heuristic and may drop events. Decode logic assumes a fixed 4-DW legacy IV format. Clock/power gating hooks are no-ops, so power tuning is delegated elsewhere or unsupported here.
- Study notes: this file is a good reference for the older interrupt-ring model before newer SOC common layers took over more shared infrastructure.
