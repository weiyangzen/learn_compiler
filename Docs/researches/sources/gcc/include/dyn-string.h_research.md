# Research: sources/gcc/include/dyn-string.h

## Purpose
This header defines a small heap-backed dynamic string abstraction for C code. It packages buffer pointer, allocated size, and logical length into a single handle type and exposes common string mutation operations.

## Important APIs/data structures
The central type is `struct dyn_string`, accessed through the pointer typedef `dyn_string_t`. Its fields are `allocated`, `length`, and `char *s`, where `s` is always intended to be NUL-terminated. Convenience macros expose `dyn_string_length`, `dyn_string_buf`, and `dyn_string_compare`. The procedural API covers lifecycle (`dyn_string_init`, `dyn_string_new`, `dyn_string_delete`, `dyn_string_release`, `dyn_string_resize`, `dyn_string_clear`), copying/insertion (`dyn_string_copy`, `dyn_string_copy_cstr`, `dyn_string_insert`, `dyn_string_insert_cstr`, `dyn_string_insert_char`), concatenation (`dyn_string_prepend`, `dyn_string_prepend_cstr`, `dyn_string_append`, `dyn_string_append_cstr`, `dyn_string_append_char`), substring extraction, and equality.

## Control flow
The header only declares operations, but the intended runtime pattern is straightforward: initialize or allocate a string, mutate it through append/prepend/insert helpers that may resize backing storage, and either delete it or release the raw `char *` when transferring ownership out of the abstraction. The macro accessors assume the struct invariants already hold.

## Dependencies
It uses `strcmp` in the `dyn_string_compare` macro, so includers or implementations must ensure the appropriate C library declaration is visible. The header otherwise depends only on standard C linkage handling through `extern "C"`.

## Integration points
This is a generic utility API suited to GCC/libiberty-style C code that wants a portable mutable string without exposing realloc logic at every call site. The raw-buffer accessor and release function make it easy to interoperate with APIs expecting ordinary NUL-terminated strings.

## Risks
The typedef makes `dyn_string_t` a pointer, so ownership and nullability are easy to obscure in calling code. The use of `int` for `allocated` and `length` can become a limit or overflow hazard for very large strings. Because the compare macro expands to `strcmp`, passing a null or partially initialized handle is immediately unsafe. The header does not document return-value conventions beyond the signatures, so callers must know whether nonzero means success or error from implementation context.

## Test/build signals
The API surface is compact and stable-looking, with explicit create/delete/release boundaries. Build validation should ensure C and C++ linkage compatibility and that all declared functions are provided. Good tests would cover ownership transfer after `dyn_string_release`, resizing behavior, NUL termination after mutations, and insertion at boundary positions.
