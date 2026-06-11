# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm4908.c

Source group: `group-002995-0b77e0345839`
Grouped report: `Docs/researches/groups/group-002995-0b77e0345839_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-bcm4908.c`
- **Purpose:** BCM4908 pinmux-only driver that maps named functions/groups onto a test-port programming interface.
- **Important symbols/config:** `BCM4908_TEST_PORT_*` registers; `struct bcm4908_pinctrl_pin_setup` encodes pin number plus hardware function value; large static group/function tables define the public mux API.
- **Dependencies/integration:** Uses generic pinctrl/pinmux helpers from `../core.h` and `../pinmux.h`; matched by `brcm,bcm4908-pinctrl`; probe dynamically allocates pin names `pin0`..`pin85`.
- **Behavior notes:** `bcm4908_pinctrl_set_mux()` ignores `func_selector` at programming time and instead writes the per-group `(pin,function)` pairs into the test-port command register sequence under a mutex. The function table is mainly a policy layer restricting which groups are legal under each function name.
- **Risks:** Group/function registration return values are not checked. Because group data hardcodes mux values, correctness depends entirely on the static tables rather than runtime validation of `func_selector`.
- **Study notes:** This is a pure data-driven mux driver with no GPIO or pinconf layer; the interesting part is how groups encode hardware function numbers directly.
