# LuaJIT FFI implementation in Lua

... but with some minimal binding for javascript, via the 'js' namespace.

This was my original interoperability layer with my LuaJIT code running in [web browser](http://github.com/thenumbernine/lua-ffi-wasm).

I got rid of it in favor of an emscripten-based [C FFI drop-in library](https://github.com/thenumbernine/luaffifb).

I can't vouch for it, I forget what features it has, looks like it is missing bitfields.

It's here for educational purposes.

# problems still:

- Missing references
- Missing bitfields
- Missing `$` type arguments
- Missing `__new` metamethod
- Missing function pointers
- Missing const
- Missing volatile
- Missing library support
