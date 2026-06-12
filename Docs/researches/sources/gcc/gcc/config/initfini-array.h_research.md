# Research: sources/gcc/gcc/config/initfini-array.h

## Purpose
This header enables ELF targets that support `.init_array` and `.fini_array` to use array-based constructor/destructor registration instead of legacy `.ctors` and `.dtors` sections.

## Important APIs/Data Structures
The file defines `USE_INITFINI_ARRAY` and redirects `TARGET_ASM_CONSTRUCTOR` to `default_elf_init_array_asm_out_constructor` and `TARGET_ASM_DESTRUCTOR` to `default_elf_fini_array_asm_out_destructor`. It also clears the legacy section asm-op macros so target code can rely on array-section hooks instead.

## Control Flow
All behavior is gated by `HAVE_INITFINI_ARRAY_SUPPORT`. When that configure-time capability is true, constructor and destructor emission flows through the default ELF init-array helpers and not through legacy init/fini section strings.

## Dependencies
It depends on the configure macro `HAVE_INITFINI_ARRAY_SUPPORT` and on GCC’s default ELF constructor/destructor asm-out helpers. It is designed to be included by target headers that want a shared policy instead of duplicating array support.

## Integration Points
The integration point is GCC’s static initialization pipeline. Any target including this header inherits the ELF init-array contract, which affects code generation for global constructors, finalizers, crt startup integration, and toolchain expectations at link/load time.

## Risks
The main risk is inclusion on a target whose runtime or linker does not truly support init/fini arrays. Because the file undefines legacy section operators, an incorrect capability probe would redirect constructor emission into sections the runtime never processes.

## Test/Build Signals
Signals include correct constructor/destructor section names in assembly, successful linking with crt objects that consume `.init_array`/`.fini_array`, and runtime tests that verify global object initialization and destruction ordering still occurs.
