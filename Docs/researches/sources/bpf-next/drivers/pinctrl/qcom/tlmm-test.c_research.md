# Research: sources/bpf-next/drivers/pinctrl/qcom/tlmm-test.c

Source group: `group-003035-af505b1c03a5`
Grouped report: `Docs/researches/groups/group-003035-af505b1c03a5_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/tlmm-test.c`
Purpose: KUnit-based hardware validation for Qualcomm TLMM interrupt handling. It toggles a chosen GPIO by directly rewriting TLMM pull bits and checks interrupt counts for edge/level/hardirq/threaded cases.

Important symbols/configuration:
- Module params: `gpio` selects the test pin; `name` selects a TLMM `reg-names` region, defaulting to `"default_region"`.
- `tlmm_suite` holds the mapped TLMM base, target pin register, mapped IRQ, and precomputed register values for forced-low/high bias.
- `struct tlmm_test_priv` carries per-test counters and scripted hardirq/threaded actions using `TLMM_TEST_*` bit flags.
- `tlmm_test_intr_fn()` and `tlmm_test_intr_thread_fn()` can both count, drive the line, and schedule follow-up toggles.
- `tlmm_of_match[]` currently allows only `qcom,sc8280xp-tlmm` and `qcom,x1e80100-tlmm`.

Dependencies/integration:
- Uses KUnit, OF address/IRQ helpers, direct MMIO (`readl`/`writel`), and Linux IRQ APIs.
- The test bypasses the pinctrl and gpiolib configuration layers after initial IRQ mapping; it directly edits the TLMM register for one pin using hardcoded pull-field semantics.

Risks:
- Hardware-dependent and non-hermetic: it requires an unused, non-connected GPIO and mutates a live TLMM register on the running system.
- The assumptions `TLMM_REG_SIZE = 0x1000`, `MSM_PULL_DOWN = 1`, and `MSM_PULL_UP = 3` are only guarded by the allowlist comment, not probed dynamically.
- `suite_init` fails entirely if the requested GPIO or region is wrong; there is no skip path for unsupported hardware.
- Because the line is driven by pull configuration rather than an external source, behavior may depend on board leakage or bias environment.

Study notes:
- This is more of a board-level regression test than a pure unit test.
- The test matrix is a good summary of expected TLMM interrupt semantics: silent line, explicit edge/level pulses, chained retriggers from handler/thread, and delivery after `disable_irq()`.
