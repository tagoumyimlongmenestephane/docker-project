FROM ubuntu

WORKDIR /app

COPY requirements.txt /app/

COPY . /app/

RUN apt-get update && apt-get install -y python3 python3-pip

EXPOSE 8000

ENTRYPOINT ["python3", "manage.py"]

CMD ["manage.py", "0.0.0.0:8000"]

