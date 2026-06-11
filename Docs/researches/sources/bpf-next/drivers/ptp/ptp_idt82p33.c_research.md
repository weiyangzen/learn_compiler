# Research: sources/bpf-next/drivers/ptp/ptp_idt82p33.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/ptp_idt82p33.c`
Purpose: PHC driver for IDT/Renesas 82P33xxx clock devices with firmware loading, per-PLL PHC registration, EXTS polling, per-output control, DCO/DDCO adjustment, and triggered ToD reads/writes.

Important symbols/configuration: module params `phase_snap_threshold` and `firmware`; two-channel `pin_config`; per-channel state in `struct idt82p33_channel`; driver-level masks `pll_mask`, `output_mask`, and `extts_mask` can be overridden by firmware metadata records.

Dependencies: depends on `rsmu` regmap/lock, `idt82p33_reg.h`, delayed work, PTP core, and `ptp_private.h` pin/event helpers.

Integration role: can register up to two PHCs, one per enabled PLL, while disabled PLL channels may still serve EXTS infrastructure. Exposes write-phase, fine frequency, adjtime, perout, and EXTS through standard `ptp_clock_info`.

Risks: adjtime path has several modes and workarounds (`ddco`, immediate snap, internal-triggered write, delayed workaround) that are timing sensitive; firmware parsing both updates device registers and alters driver masks, so bad firmware can change topology and runtime behavior.

Study notes: begin with `idt82p33_probe()` and `idt82p33_enable_channel()`. For runtime behavior, `idt82p33_adjtime()` and `idt82p33_extts_enable()/extts_check()` are the highest-signal paths.
