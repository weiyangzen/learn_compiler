# Research: sources/bpf-next/include/linux/via_i2c.h

Source group: `group-003822-29b0ceb23dad`
Grouped report: `Docs/researches/groups/group-003822-29b0ceb23dad_research.md`

## `sources/bpf-next/include/linux/via_i2c.h`
Purpose: VIA framebuffer I2C helper declarations. Important symbols: `via_i2c_stuff`, byte/bytes read-write helpers, adapter lookup, init/exit. Dependencies: I2C core and bit-banging algorithm. Integration role: exposes board/display-bus access for VIA framebuffer/display support. Risks: `u16 is_active` suggests non-bool state and older conventions; adapter selection uses `enum viafb_i2c_adap`, so callers must use fixed port IDs. Study notes: `algo_bit_data` indicates software-driven I2C over GPIO/I2C ports.
