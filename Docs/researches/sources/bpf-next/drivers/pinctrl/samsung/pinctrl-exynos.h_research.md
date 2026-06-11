# Research: sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos.h

Source group: `group-003057-a1671439f6aa`
Grouped report: `Docs/researches/groups/group-003057-a1671439f6aa_research.md`

## `sources/bpf-next/drivers/pinctrl/samsung/pinctrl-exynos.h`
- Purpose: Exynos-specific constants, initializer macros, helper structs, and function prototypes used by both descriptor files and the Exynos runtime implementation.
- Important symbols: register offsets for GPIO/WKUP EINT blocks (`EXYNOS_GPIO_ECON_OFFSET`, `EXYNOS7_WKUP_*`, `EXYNOSAUTO_SVC_OFFSET`), trigger encodings, filter-bit definitions, and many bank-construction macros (`EXYNOS_PIN_BANK_*`, `EXYNOS5433_*`, `EXYNOS850_*`, `EXYNOSV920_*`, `GS101_*`, `ARTPEC_*`).
- Integration role: macros populate `struct samsung_pin_bank_data` with the right bank type, interrupt type, filter offset, and optional ExynosAuto per-bank EINT register offsets; `struct exynos_weint_data` and `struct exynos_muxed_weint_data` are the handler payloads used in `pinctrl-exynos.c`.
- Dependencies: assumes TU-local bank-type symbols such as `bank_type_off` or `exynos850_bank_type_off` exist where macros are expanded, which is why the descriptor `.c` files define them before using the macros.
- Risks and study notes: the macros are compact but encode important ABI-like layout decisions; because they rely on symbol names rather than passed arguments, moving them outside the intended source files would fail or subtly change behavior.
