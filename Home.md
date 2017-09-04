Welcome to the mdx_embedly wiki!

# How to Upload PyPi

```
$ pip install wheel twine
$ python setup.py sdist bdist_wheel
$ twine upload dist/* --skip-existing
```

### Upgrade an uploaded package

1. Login to PyPI
2. Move purpose verson
3. Remove purpose file
4. Retry upload on local