# Research: sources/bpf-next/drivers/gpu/drm/radeon/atombios_i2c.c

Source group: `group-001772-671602e3b18f`
Grouped report: `Docs/researches/groups/group-001772-671602e3b18f_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/atombios_i2c.c`
- Purpose: hardware-assisted I2C transactions via AtomBIOS `ProcessI2cChannelTransaction`.
- Important symbols:
  - `TARGET_HW_I2C_CLOCK`: fixed Atom request speed (`50`).
  - `ATOM_MAX_HW_I2C_WRITE` / `ATOM_MAX_HW_I2C_READ`: Atom interface limits, not hardware limits.
  - `radeon_process_i2c_ch`: single low-level transaction builder using Atom scratch space.
  - `radeon_atom_hw_i2c_xfer`: Linux `i2c_adapter` transfer entry point with chunking.
  - `radeon_atom_hw_i2c_func`: advertises `I2C_FUNC_I2C | I2C_FUNC_SMBUS_EMUL`.
- Dependencies/configuration: `radeon_i2c_chan`, Atom scratch mutexing, Linux I2C core, and `radeon_atom_copy_swap` for readback conversion.
- Integration role: provides the bus transport for DDC/EDID and related connector-side I2C operations when Radeon uses Atom-backed HW I2C instead of bit-banging.
- Risks:
  - Writes longer than 3 bytes are split into multiple Atom transactions; devices that require atomic multi-byte write semantics may be sensitive.
  - The register-index convention (`buf[0]` as `ucRegIndex`, remaining bytes packed into a 16-bit field) is Atom-specific and easy to misuse.
  - Error reporting is coarse: any non-success Atom status becomes `-EIO`.
- Study notes: compare this with the DP AUX path; both use Atom scratch-buffer transactions and explicit mutexing, but AUX has its own packet framing while HW I2C exposes Linux `i2c_msg` chunking.
