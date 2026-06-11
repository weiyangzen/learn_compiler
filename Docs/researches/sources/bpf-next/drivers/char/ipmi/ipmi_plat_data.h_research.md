# Research: sources/bpf-next/drivers/char/ipmi/ipmi_plat_data.h

Source group: `group-001085-bab8cddaa7a4`
Grouped report: `Docs/researches/groups/group-001085-bab8cddaa7a4_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_plat_data.h`
- **Purpose:** Small shared definition header for IPMI platform-device construction.
- **Important symbols/config:** `enum ipmi_plat_interface_type` distinguishes `IPMI_PLAT_IF_SI` vs `IPMI_PLAT_IF_SSIF`; `struct ipmi_plat_data` carries interface type, SI subtype, address space, base address, register layout, IRQ, slave address, and `enum ipmi_addr_src`.
- **Dependencies:** Includes `<linux/ipmi.h>` for address-source enums; declares `ipmi_platform_add()`.
- **Integration role:** Common ABI between discovery/parsing modules and the platform-device helper implementation.
- **Risks:** Semantics of `type` and `space` are overloaded by interface kind (`si_type`/`addr_space` for SI, interface number/I2C-oriented meaning for SSIF), so callers must populate fields consistently.
- **Study notes:** Treat this as construction metadata, not runtime state. It matters mainly because several code paths write into the same structure before calling `ipmi_platform_add()`.
