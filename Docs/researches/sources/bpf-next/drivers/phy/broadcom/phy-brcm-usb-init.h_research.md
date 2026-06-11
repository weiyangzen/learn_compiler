# Research: sources/bpf-next/drivers/phy/broadcom/phy-brcm-usb-init.h

Source group: `group-002974-715e234932e4`
Grouped report: `Docs/researches/groups/group-002974-715e234932e4_research.md`

## `sources/bpf-next/drivers/phy/broadcom/phy-brcm-usb-init.h`
- Purpose: shared interface/header for Broadcom USB PHY init backends, defining the register-selection model, init parameter block, and portable MMIO helpers.
- Important symbols/configuration: `enum brcmusb_reg_sel` indexes the `regs[]` array; `struct brcm_usb_init_params` carries mapped bases, polarity/mode settings, chip IDs, selected family metadata, optional syscon, and wake state; `struct brcm_usb_init_ops` defines the backend lifecycle hooks.
- Dependencies: uses Linux `regmap`, generic MMIO types, and build-time endianness config. The inline `brcm_usb_readl()` / `brcm_usb_writel()` special-case big-endian MIPS to preserve bus semantics.
- Integration role: the main PHY driver fills `brcm_usb_init_params`, chooses one family init function, then uses inline wrappers like `brcm_usb_init_common()` and `brcm_usb_set_dual_select()` to dispatch through `ops`.
- ABI/tooling relevance: macros such as `USB_CTRL_REG`, `USB_CTRL_MASK`, `USB_CTRL_SET`, and `USB_CTRL_UNSET` are the local register-access ABI for Broadcom-specific init code; external backends must match these conventions.
- Risks: all wrappers assume `ini->ops` is valid and that register bases were populated consistently with `enum brcmusb_reg_sel`; misuse becomes null dereference or bad MMIO rather than a guarded failure.
- Study notes: treat this file as the contract. The `.c` init backends are thin implementations behind this API.
